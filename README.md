# Book Review App: Deployment with Ansible and Azure DevOps

This project automates the deployment of a three-tier Book Review application on two Azure VMs using Ansible and Azure DevOps.

I built this project to learn how to automate server configuration and application deployment instead of configuring each server manually.

The infrastructure is provisioned separately using Terraform: [book-review-infra](https://github.com/ANJANA-MM/book-review-infra).

---

## Architecture

```text
Deployment workflow:

GitHub → Azure DevOps pipeline → Self-hosted agent (Ansible)
                                          │
                         ┌────── SSH ─────┴───── SSH ──────┐
                         ▼                                 ▼
                   Frontend VM                        Backend VM

Application communication:

Browser ── HTTP 3000 ──→ Frontend VM (Next.js, PM2)
    │
    └──── HTTP 3001 ──→ Backend VM (Node.js, Express, PM2)
                              │
                              └── TCP 3306 ──→ Azure MySQL
                                                Flexible Server
```

Ansible connects to both VMs over SSH to configure the servers and deploy the application.

The frontend runs on port 3000, and the browser sends API requests to the backend on port 3001. The backend connects to Azure MySQL Flexible Server to store and retrieve application data.

---

## Tools

| Tool | Purpose |
| --- | --- |
| Ansible | Server configuration and application deployment |
| Azure DevOps | Pipeline automation |
| PM2 | Application process management |
| Azure MySQL | Application database |
| GitHub | Version control |

---

## What Ansible does

I organized the Ansible configuration into three roles under `ansible/roles/`. The `ansible/site.yml` playbook runs them in the following order:

| Role | Runs on | What it does |
| --- | --- | --- |
| Common | Both VMs | Installs essential packages, including Git, the MySQL client, Node.js 18 and PM2 |
| Backend | Backend VM | Clones the repository, installs dependencies, creates the PM2 configuration with database and application settings, and notifies a handler to start or restart the backend |
| Frontend | Frontend VM | Clones the repository, installs dependencies, sets the backend API URL, builds the frontend and starts it in development mode using PM2 |

The inventory defines the target servers, while group variables define the configuration required by each application component.

---

## Steps

1. **Provision the infrastructure**

   Created the Azure infrastructure using Terraform and collected the frontend public IP, backend public IP and MySQL FQDN.

2. **Configure the inventory**

   Added the frontend and backend VM IP addresses to `ansible/inventory.ini`.

3. **Configure application variables**

   Updated the application and database settings in:

   - `ansible/group_vars/backend.yml`
   - `ansible/group_vars/frontend.yml`

   The public repository uses placeholders. For a new deployment, provide your own values and manage secrets using Ansible Vault or a pipeline configured to supply secret variables. Do not commit actual passwords or JWT secrets to Git.

4. **Configure SSH authentication**

   Uploaded the SSH private key (`id_rsa`) to Azure DevOps Secure Files. The pipeline downloads it to the self-hosted agent and sets its file permissions.

5. **Configure the application pipeline**

   Connected the GitHub repository to Azure DevOps using `azure-pipeline.yaml`.

   The pipeline runs on a self-hosted agent and triggers on pushes to the `main` branch.

6. **Run the Ansible playbook**

   The pipeline installs Ansible and SSH dependencies, then executes:

   ```bash
   cd ansible
   ansible-playbook -i inventory.ini site.yml --ssh-extra-args "-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null"
   ```

   SSH host key verification is disabled in this learning setup. For a real deployment, configure trusted host keys instead.

7. **Verify the application**

   Open the frontend VM's public address on port 3000 and check that the application retrieves book data from the backend.

---

## Screenshots

### Application pipeline run

![Pipeline run](images/pipeline.png)

The successful Azure DevOps application pipeline run, showing the Ansible playbook configuring the target VMs.

<br>

### App in the browser

![App in the browser](images/book-review-app.png)

The Book Review application accessed through the frontend VM's public IP address.

---

---

## A problem I fixed

I identified a mismatch between the frontend and backend port configurations.

The frontend was configured to send API requests to port 3001, while the backend defaults to port 5000 when the `PORT` environment variable is not provided.

Although the backend port was defined in the Ansible group variables, it was not passed to the application through PM2.

I corrected the backend role in `ansible/roles/backend/tasks/main.yml` by adding the following environment variable to the PM2 configuration:

```javascript
PORT: '{{ backend_app_port }}'
```

This aligns the backend port configuration with the frontend API address.

---

## What I learned

- How to use Ansible roles to separate common server configuration from frontend and backend deployment.

- How to use inventory and group variables to configure different servers without hardcoding deployment-specific values into the roles.

- How to run Ansible through an Azure DevOps pipeline and use Secure Files for SSH authentication.

- How to configure application environment variables and manage Node.js processes with PM2.

One improvement I would make is to automate the transfer of Terraform outputs to Ansible instead of updating the inventory and group variables manually.
