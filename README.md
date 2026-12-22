# GCP Shared VPC Networking

![Google Cloud](https://img.shields.io/badge/Google%20Cloud-Shared%20VPC-4285F4?logo=googlecloud&logoColor=white)
![Cloud NAT](https://img.shields.io/badge/Cloud%20NAT-Private%20Egress-4285F4?logo=googlecloud&logoColor=white)
![Networking](https://img.shields.io/badge/Networking-Segmentation%20%26%20Logging-green)

A Shared VPC network on Google Cloud, built and tested from Cloud Shell. A dedicated **host project** owns the network, and the `dev-workload` **service project** runs VMs on it. The design uses tiered subnets, private egress through **Cloud NAT** with a reserved IP, **Private Google Access**, SSH through **Identity-Aware Proxy** with no public IPs, firewall rules that allow only one direction between tiers, and flow and firewall logging. Every control is proven with a test, not just configured.

This project uses the organization and the `dev-workload` project created by my [gcp-landing-zone-terraform](https://github.com/Zeusthe4/gcp-landing-zone-terraform) repository, but is otherwise standalone.

---

## What this deploys

| Resource | Purpose |
|---|---|
| Host project `net-host-<suffix>` | Owns the VPC network, subnets, NAT, and firewall rules. Created in the `shared-services` folder |
| Shared VPC attachment | Lets the `dev-workload` service project use the host project's subnets |
| VPC `shared-vpc` (custom mode) | One network with no automatic subnets |
| `subnet-app` (10.10.0.0/24) | App tier. Private Google Access, flow logs, internet egress through NAT |
| `subnet-data` (10.10.1.0/24) | Data tier. Private Google Access and flow logs, **no internet egress** |
| Cloud Router and Cloud NAT | Private egress for the app tier only, using a reserved static IP |
| Firewall rules | IAP SSH, one-way app to data traffic, and a logged deny for everything else inbound |
| Two VMs in `dev-workload` | `vm-app` and `vm-data`, with no external IPs and dedicated service accounts |
| Subnet-level IAM | The deploying user holds `networkUser` on these two subnets only |

## Architecture

```mermaid
flowchart LR
  subgraph HOST["Host project: net-host"]
    subgraph VPC["VPC shared-vpc, custom mode"]
      SA["subnet-app 10.10.0.0/24"]
      SD["subnet-data 10.10.1.0/24"]
    end
    NAT["Cloud NAT with reserved IP, app subnet only"]
  end
  subgraph SVC["Service project: dev-workload"]
    VA["vm-app, no external IP"]
    VD["vm-data, no external IP"]
  end
  IAP["Identity-Aware Proxy"]
  NET["Internet"]
  GAPI["Google APIs via Private Google Access"]

  VA --- SA
  VD --- SD
  IAP -->|"SSH on tcp 22"| VA
  IAP -->|"SSH on tcp 22"| VD
  VA -->|"tcp 8080 allowed"| VD
  VD -.->|"blocked and logged"| VA
  SA --> NAT
  NAT --> NET
  SA --> GAPI
  SD --> GAPI
```

## Design decisions

| Decision | Alternatives considered | Why |
|---|---|---|
| **Shared VPC** with a host and service project | VPC peering, one VPC per project | Central network and security control with delegated workload ownership. One set of firewall rules and subnets instead of many peered networks, and no transitive routing limits |
| **Host project in the `shared-services` folder** | Put networking in the workload project | Separates who manages the network from who runs workloads, and matches the landing zone hierarchy |
| **Custom-mode VPC** | Auto-mode VPC | Full control over IP ranges, avoiding overlaps with on-premises or other networks later |
| **Subnet-level `networkUser`** | Project-level `networkUser` | Least privilege: the user can attach VMs only to the subnets they need |
| **Two tiers, with NAT on the app tier only** | NAT for all subnets | Shows egress control: the data tier has no internet path at all |
| **Private Google Access** on both subnets | Public IPs on VMs | VMs reach Google APIs without external addresses |
| **Reserved static NAT IP** | Auto-allocated NAT IPs | A predictable egress address that partners can allowlist |
| **IAP for SSH, no external IPs** | Bastion host, public SSH | No exposed SSH ports, and access is controlled by IAM and logged |
| **Network tags for firewall targeting** | Service accounts as targets | Tags are straightforward in Shared VPC. Service accounts are stronger because IAM controls them while anyone who can edit an instance can change its tags, so that is on the roadmap |
| **Explicit logged deny rule** | Rely on the implicit deny | The implicit deny cannot be logged. An explicit rule at low priority produces evidence of blocked traffic |
| **Flow logs on both subnets** | No flow logging | Visibility into allowed traffic for troubleshooting and audits, at moderate sampling to control cost |
| **Delete the default network in the host project** | Leave it | A landing zone should not have a default network with open rules |
| **Verify with tests** | Trust the configuration | Each control has a pass or fail test that can be re-run with `scripts/verify.sh` |

## Repository structure

```
.
├── README.md
├── .gitignore
├── LICENSE
├── scripts/
│   ├── verify.sh        # Re-runs the connectivity tests
│   └── teardown.sh      # Removes everything created here
└── docs/images/         # Screenshots
```

## Prerequisites

- A Google Cloud **Organization** (Shared VPC requires one)
- The `dev-workload` project from the landing zone (any project in the organization works as the service project)
- A billing account, and permission to link projects to it
- Roles on the organization for the deploying user: Shared VPC Admin (`compute.xpnAdmin`) and Project Creator
- Cloud Shell

## Step-by-step deployment

### Step 1: Set and save variables

Names are case-sensitive. Saving them to a file lets you restore a reset Cloud Shell session with one command.

```bash
export REGION="us-east1"
export ZONE="us-east1-b"
export ME=$(gcloud config get-value account)
export ORG_ID=$(gcloud organizations list --format="value(name.basename())" | head -n1)
export BILLING_ACCOUNT=$(gcloud billing accounts list --filter="open=true" --format="value(name.basename())" | head -n1)
export SERVICE_PROJECT=$(gcloud projects list --filter="name:dev-workload" --format="value(projectId)")
export SHARED_FOLDER_ID=$(gcloud resource-manager folders list --organization=$ORG_ID --filter="displayName=shared-services" --format="value(name.basename())")
export SUFFIX=$(date +%s | tail -c 6)
export HOST_PROJECT="net-host-${SUFFIX}"
export APP_SA="vm-app-sa@${SERVICE_PROJECT}.iam.gserviceaccount.com"
export DATA_SA="vm-data-sa@${SERVICE_PROJECT}.iam.gserviceaccount.com"

cat > ~/net-vars.sh << EOF
export REGION="$REGION"
export ZONE="$ZONE"
export ME="$ME"
export ORG_ID="$ORG_ID"
export BILLING_ACCOUNT="$BILLING_ACCOUNT"
export SERVICE_PROJECT="$SERVICE_PROJECT"
export SHARED_FOLDER_ID="$SHARED_FOLDER_ID"
export SUFFIX="$SUFFIX"
export HOST_PROJECT="$HOST_PROJECT"
export APP_SA="$APP_SA"
export DATA_SA="$DATA_SA"
EOF
```

Check that every value printed. If a variable is ever blank, run `source ~/net-vars.sh`. The file is excluded from the repository.

### Step 2: Grant the Shared VPC admin role

```bash
for ROLE in roles/compute.xpnAdmin roles/resourcemanager.projectCreator; do
  gcloud organizations add-iam-policy-binding $ORG_ID \
    --member="user:${ME}" --role="$ROLE" --condition=None --quiet
done
```

Role changes can take a couple of minutes to apply.

### Step 3: Create the host project

```bash
if [ -n "$SHARED_FOLDER_ID" ]; then
  gcloud projects create $HOST_PROJECT --folder=$SHARED_FOLDER_ID --name="net-host"
else
  gcloud projects create $HOST_PROJECT --organization=$ORG_ID --name="net-host"
fi

gcloud billing projects link $HOST_PROJECT --billing-account=$BILLING_ACCOUNT

gcloud services enable compute.googleapis.com --project=$HOST_PROJECT
gcloud services enable compute.googleapis.com iap.googleapis.com --project=$SERVICE_PROJECT
```

### Step 4: Remove the default network from the host project

The landing zone's `skipDefaultNetworkCreation` policy covers only the non-production folder, so the host project receives a default network when Compute is enabled.

```bash
for R in $(gcloud compute firewall-rules list --project=$HOST_PROJECT --filter="network:default" --format="value(name)"); do
  gcloud compute firewall-rules delete $R --project=$HOST_PROJECT --quiet
done
gcloud compute networks delete default --project=$HOST_PROJECT --quiet
gcloud compute networks list --project=$HOST_PROJECT
```

The final command should list nothing.

### Step 5: Enable Shared VPC and attach the service project

```bash
gcloud compute shared-vpc enable $HOST_PROJECT
gcloud compute shared-vpc associated-projects add $SERVICE_PROJECT --host-project=$HOST_PROJECT
gcloud compute shared-vpc list-associated-resources $HOST_PROJECT
```

![Shared VPC host project with the attached service project](https://github.com/user-attachments/assets/cebe2819-caa4-44b8-ae22-2f76dab5ff93)


### Step 6: Create the VPC and subnets

```bash
gcloud compute networks create shared-vpc \
  --project=$HOST_PROJECT --subnet-mode=custom --bgp-routing-mode=regional

for T in "app 10.10.0.0/24" "data 10.10.1.0/24"; do
  set -- $T
  gcloud compute networks subnets create subnet-$1 \
    --project=$HOST_PROJECT --network=shared-vpc --region=$REGION --range=$2 \
    --enable-private-ip-google-access \
    --enable-flow-logs --logging-aggregation-interval=interval-5-min \
    --logging-flow-sampling=0.5 --logging-metadata=include-all
done

gcloud compute networks subnets list --project=$HOST_PROJECT \
  --format="table(name,region.basename(),ipCidrRange,privateIpGoogleAccess,logConfig.enable)"
```

![Subnets with Private Google Access and flow logs enabled](https://github.com/user-attachments/assets/b3b1fd21-3d3f-4c52-b71e-f3c6e78fd413)


### Step 7: Grant subnet-level access

```bash
for S in subnet-app subnet-data; do
  gcloud compute networks subnets add-iam-policy-binding $S \
    --project=$HOST_PROJECT --region=$REGION \
    --member="user:${ME}" --role="roles/compute.networkUser"
done
```

### Step 8: Create Cloud NAT for the app tier only

```bash
gcloud compute addresses create nat-ip --project=$HOST_PROJECT --region=$REGION

gcloud compute routers create nat-router \
  --project=$HOST_PROJECT --network=shared-vpc --region=$REGION

gcloud compute routers nats create nat-app \
  --project=$HOST_PROJECT --router=nat-router --region=$REGION \
  --nat-external-ip-pool=nat-ip \
  --nat-custom-subnet-ip-ranges=subnet-app \
  --enable-logging --log-filter=ERRORS_ONLY

gcloud compute addresses describe nat-ip --project=$HOST_PROJECT --region=$REGION --format="value(address)"
```

### Step 9: Create the firewall rules

```bash
gcloud compute firewall-rules create allow-iap-ssh \
  --project=$HOST_PROJECT --network=shared-vpc --direction=INGRESS --priority=1000 \
  --action=ALLOW --rules=tcp:22 --source-ranges=35.235.240.0/20 --target-tags=app,data

gcloud compute firewall-rules create allow-app-to-data \
  --project=$HOST_PROJECT --network=shared-vpc --direction=INGRESS --priority=1000 \
  --action=ALLOW --rules=tcp:8080 --source-tags=app --target-tags=data

gcloud compute firewall-rules create deny-all-ingress-logged \
  --project=$HOST_PROJECT --network=shared-vpc --direction=INGRESS --priority=65000 \
  --action=DENY --rules=all --source-ranges=0.0.0.0/0 --enable-logging
```

| Rule | Priority | Effect |
|---|---|---|
| `allow-iap-ssh` | 1000 | IAP's fixed range (35.235.240.0/20) can reach SSH on both tiers |
| `allow-app-to-data` | 1000 | Only app-tagged VMs can reach data-tagged VMs, on port 8080 |
| `deny-all-ingress-logged` | 65000 | Everything else inbound is denied and logged |

![Firewall rules](https://github.com/user-attachments/assets/e18045a1-1ae9-4d52-88d8-b074b61b73a5)


### Step 10: Create the VMs in the service project

```bash
gcloud iam service-accounts create vm-app-sa  --project=$SERVICE_PROJECT --display-name="App tier VM"
gcloud iam service-accounts create vm-data-sa --project=$SERVICE_PROJECT --display-name="Data tier VM"

for ROLE in roles/iap.tunnelResourceAccessor roles/compute.osAdminLogin; do
  gcloud projects add-iam-policy-binding $SERVICE_PROJECT \
    --member="user:${ME}" --role="$ROLE" --condition=None --quiet
done

gcloud compute instances create vm-app \
  --project=$SERVICE_PROJECT --zone=$ZONE --machine-type=e2-micro \
  --subnet=projects/$HOST_PROJECT/regions/$REGION/subnetworks/subnet-app \
  --no-address --tags=app --service-account=$APP_SA --scopes=logging-write \
  --image-family=debian-12 --image-project=debian-cloud \
  --metadata=enable-oslogin=TRUE --shielded-secure-boot

gcloud compute instances create vm-data \
  --project=$SERVICE_PROJECT --zone=$ZONE --machine-type=e2-micro \
  --subnet=projects/$HOST_PROJECT/regions/$REGION/subnetworks/subnet-data \
  --no-address --tags=data --service-account=$DATA_SA --scopes=logging-write \
  --image-family=debian-12 --image-project=debian-cloud \
  --metadata=enable-oslogin=TRUE --shielded-secure-boot

gcloud compute instances list --project=$SERVICE_PROJECT \
  --format="table(name,zone.basename(),networkInterfaces[0].networkIP,networkInterfaces[0].accessConfigs[0].natIP)"
```

Both VMs live in `dev-workload` but use the host project's subnets. They show internal addresses and no external IP.

![VMs with internal IPs only](https://github.com/user-attachments/assets/527bf04f-fde8-40bf-8429-9e7667f672f0)


## Tests

### Test 1: The app tier egresses through the reserved NAT IP

```bash
gcloud compute ssh vm-app --project=$SERVICE_PROJECT --zone=$ZONE \
  --tunnel-through-iap --quiet --command="curl -s --max-time 10 https://ifconfig.me; echo"

gcloud compute addresses describe nat-ip --project=$HOST_PROJECT --region=$REGION --format="value(address)"
```

Result: the two addresses match.

![Egress IP matches the reserved NAT address](https://github.com/user-attachments/assets/95aa2992-d7dd-48df-b10b-61afdef1fa4b)


### Test 2: The data tier reaches Google APIs but not the internet

```bash
gcloud compute ssh vm-data --project=$SERVICE_PROJECT --zone=$ZONE \
  --tunnel-through-iap --quiet --command="curl -s -o /dev/null -w 'google apis: %{http_code}\n' --max-time 10 https://www.googleapis.com/discovery/v1/apis; curl -s -o /dev/null -w 'internet: %{http_code}\n' --max-time 8 https://example.com || echo 'internet: blocked'"
```

Result: `google apis: 200` through Private Google Access, and the internet request is blocked, because the data subnet has no NAT.

![Data tier isolation](https://github.com/user-attachments/assets/26934b0f-5dc5-463b-9f12-8664d323466d)


### Test 3: One-way segmentation between tiers

Start a small web server on each VM:

```bash
for V in vm-app vm-data; do
  gcloud compute ssh $V --project=$SERVICE_PROJECT --zone=$ZONE \
    --tunnel-through-iap --quiet \
    --command="sudo systemd-run --unit=demo-http python3 -m http.server 8080"
done

export DATA_IP=$(gcloud compute instances describe vm-data --project=$SERVICE_PROJECT --zone=$ZONE --format="value(networkInterfaces[0].networkIP)")
export APP_IP=$(gcloud compute instances describe vm-app --project=$SERVICE_PROJECT --zone=$ZONE --format="value(networkInterfaces[0].networkIP)")
```

Then test both directions:

```bash
gcloud compute ssh vm-app --project=$SERVICE_PROJECT --zone=$ZONE \
  --tunnel-through-iap --quiet \
  --command="curl -s -o /dev/null -w 'app to data: %{http_code}\n' --max-time 8 http://$DATA_IP:8080"

gcloud compute ssh vm-data --project=$SERVICE_PROJECT --zone=$ZONE \
  --tunnel-through-iap --quiet \
  --command="curl -s -o /dev/null -w 'data to app: %{http_code}\n' --max-time 8 http://$APP_IP:8080 || echo 'data to app: blocked'"
```

Result: `app to data: 200`, and `data to app` is blocked.

![Segmentation test results](https://github.com/user-attachments/assets/6f81f7ee-efdc-4d9a-805c-b6da8874eb2b)


### Test 4: Blocked traffic appears in the firewall logs

In the console, switch to the host project and open **Logging > Logs Explorer**:

```
logName:"compute.googleapis.com%2Ffirewall"
jsonPayload.disposition="DENIED"
```

The blocked connection from the data VM to the app VM appears with the rule `deny-all-ingress-logged`.

![Firewall deny logs](https://github.com/user-attachments/assets/922c069e-fdde-42e0-a27d-4bf73a72b204)


The same tests can be re-run at any time with `scripts/verify.sh`.

## Scripts

### `scripts/verify.sh`

```bash
#!/usr/bin/env bash
# Re-runs the connectivity tests. Needs the variables from ~/net-vars.sh.
set -uo pipefail
[ -z "${HOST_PROJECT:-}" ] && source ~/net-vars.sh

SSH="gcloud compute ssh --project=$SERVICE_PROJECT --zone=$ZONE --tunnel-through-iap --quiet"
DATA_IP=$(gcloud compute instances describe vm-data --project=$SERVICE_PROJECT --zone=$ZONE --format="value(networkInterfaces[0].networkIP)")
APP_IP=$(gcloud compute instances describe vm-app --project=$SERVICE_PROJECT --zone=$ZONE --format="value(networkInterfaces[0].networkIP)")

echo "== NAT address (expected egress IP)"
gcloud compute addresses describe nat-ip --project=$HOST_PROJECT --region=$REGION --format="value(address)"
echo "== App tier egress IP"
$SSH vm-app --command="curl -s --max-time 10 https://ifconfig.me; echo"
echo "== Data tier: Google APIs and internet"
$SSH vm-data --command="curl -s -o /dev/null -w 'google apis: %{http_code}\n' --max-time 10 https://www.googleapis.com/discovery/v1/apis; curl -s -o /dev/null -w 'internet: %{http_code}\n' --max-time 8 https://example.com || echo 'internet: blocked'"
echo "== App to data (expected allowed)"
$SSH vm-app --command="curl -s -o /dev/null -w 'app to data: %{http_code}\n' --max-time 8 http://$DATA_IP:8080"
echo "== Data to app (expected blocked)"
$SSH vm-data --command="curl -s -o /dev/null -w 'data to app: %{http_code}\n' --max-time 8 http://$APP_IP:8080 || echo 'data to app: blocked'"
```

### `scripts/teardown.sh`

Asks for the host project ID before deleting anything. It removes resources in dependency order and does not delete the `dev-workload` project.

```bash
#!/usr/bin/env bash
# Removes everything this project created. Does NOT delete the dev-workload project.
set -uo pipefail
[ -z "${HOST_PROJECT:-}" ] && source ~/net-vars.sh

echo "This will delete the host project $HOST_PROJECT and the VMs in $SERVICE_PROJECT."
read -p "Type the host project ID to confirm: " CONFIRM
[ "$CONFIRM" = "$HOST_PROJECT" ] || { echo "Did not match. Aborting."; exit 1; }

gcloud compute instances delete vm-app vm-data --project=$SERVICE_PROJECT --zone=$ZONE --quiet
gcloud compute firewall-rules delete allow-iap-ssh allow-app-to-data deny-all-ingress-logged --project=$HOST_PROJECT --quiet
gcloud compute routers nats delete nat-app --router=nat-router --region=$REGION --project=$HOST_PROJECT --quiet
gcloud compute routers delete nat-router --region=$REGION --project=$HOST_PROJECT --quiet
gcloud compute addresses delete nat-ip --region=$REGION --project=$HOST_PROJECT --quiet
gcloud compute networks subnets delete subnet-app subnet-data --region=$REGION --project=$HOST_PROJECT --quiet
gcloud compute networks delete shared-vpc --project=$HOST_PROJECT --quiet

gcloud compute shared-vpc associated-projects remove $SERVICE_PROJECT --host-project=$HOST_PROJECT
gcloud compute shared-vpc disable $HOST_PROJECT

gcloud iam service-accounts delete $APP_SA --project=$SERVICE_PROJECT --quiet
gcloud iam service-accounts delete $DATA_SA --project=$SERVICE_PROJECT --quiet
for ROLE in roles/iap.tunnelResourceAccessor roles/compute.osAdminLogin; do
  gcloud projects remove-iam-policy-binding $SERVICE_PROJECT \
    --member="user:${ME}" --role="$ROLE" --quiet >/dev/null
done

gcloud projects delete $HOST_PROJECT --quiet
echo "Teardown complete. The org-level xpnAdmin role was left in place."
```

## Troubleshooting

Common issues with this setup and how to resolve them. Edit this table to reflect what you actually ran into.

| Problem | Cause | Fix |
|---|---|---|
| Variables print blank | Cloud Shell session reset | Run `source ~/net-vars.sh` |
| No firewall deny entries in Logs Explorer | Firewall logs can take several minutes to appear. The project picker may also be on the service project, or the time range too narrow | Generate fresh blocked traffic, wait 3 to 5 minutes, switch to the host project, widen the time range, and check with `gcloud logging read` first |
| Permission error enabling Shared VPC | The `xpnAdmin` role has not propagated | Wait a couple of minutes and retry |
| Subnet or network delete fails during teardown | A resource still depends on it, such as VMs in the service project, the NAT, or firewall rules | Delete in dependency order: VMs, firewall rules, NAT, router, address, subnets, network |
| Host project delete fails with a lien error | Shared VPC is still enabled on it | Remove the attached service project and disable Shared VPC first |
| SSH through IAP fails | Missing IAP or OS Login roles, a missing firewall rule, or missing network tags | Recheck the Step 10 roles, the `allow-iap-ssh` rule, and that the VMs have the `app` or `data` tag |
| `python3: command not found` on a VM | The image does not include it | Install it from the app VM, which has NAT. The data VM has no internet |

## Security notes

- The VMs have **no external IP addresses**. SSH goes through IAP, controlled by IAM and logged.
- Inbound traffic is denied by default, with one logged explicit deny, and exactly two allow rules.
- The data tier has no internet egress. Its only outbound path is Private Google Access.
- The deploying user has `networkUser` on two subnets, not on the whole host project.
- VMs use dedicated service accounts with no roles and narrow scopes.
- No service account keys are created, and the variables file is excluded from the repository.
- A known limitation: firewall targeting uses network tags, which anyone able to edit an instance can change. Service-account or secure-tag targeting is a roadmap item.

## Cost

The main costs are Cloud NAT and the reserved external IP, which bill while they exist, plus two small VMs, flow logs, and log storage. At this scale it is pennies if torn down the same day. The teardown script removes everything.

## Teardown

```bash
source ~/net-vars.sh
./scripts/teardown.sh
```

The host project shows as pending deletion for about 30 days, which is normal. The `dev-workload` project stays in place because the landing zone manages it. Optionally remove the organization-level role afterward:

```bash
gcloud organizations remove-iam-policy-binding $ORG_ID \
  --member="user:${ME}" --role="roles/compute.xpnAdmin" --quiet
```


## License

Released under the [MIT License](LICENSE).
