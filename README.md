# NextOps Industrial Dashboard

**AI-Powered Industrial Telemetry & Digital Twin Dashboard**

NextOps Industrial is a React-based frontend dashboard designed to monitor and visualize industrial operations in thermal power generation systems. It provides real-time operational insights into critical equipment, power generation metrics, equipment health, and digital twin visualizations.

## 📸 Dashboard Preview

![NextOps Industrial Dashboard](docs/dashboard-preview.png)


## 🚀 Key Features

- **Power Generation Monitoring:** Monitor power generation and operational performance.
- **Equipment Monitoring:** Track turbines, boilers, generators, and transformers.
- **Real-Time Metrics:** Visualize steam temperature, pressure, cycle efficiency, and other operational parameters.
- **Cooling & Water Systems:** Monitor cooling systems and water-related operational data.
- **Grid Synchronization:** View substation and grid synchronization information.
- **Equipment Health:** Monitor equipment status and operational conditions.
- **Digital Twin Visualization:** Visual representation of industrial systems.
- **Backend Integration:** Connect with query and copilot services through API endpoints.

## 🛠️ Technology Stack

| Technology     | Purpose                           |
| -------------- | --------------------------------- |
| React          | Frontend UI development           |
| TypeScript     | Type-safe development             |
| Vite           | Development server and build tool |
| Node.js        | JavaScript runtime                |
| NPM            | Package management                |
| Nginx          | Static frontend hosting           |
| Azure Linux VM | Application hosting               |
| Azure DevOps   | CI/CD automation                  |
| GitHub         | Source code management            |

## 📁 Project Structure

The following is an illustrative project structure. Actual folders and files may vary.

```
nextops-frontend/
│
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   ├── pages/
│   ├── services/
│   ├── hooks/
│   ├── types/
│   ├── App.tsx
│   └── main.tsx
│
├── docs/
│   └── dashboard-preview.png
│
├── .env.example
├── package.json
├── package-lock.json
├── index.html
├── vite.config.ts
└── README.md
```

## 💻 Local Development Setup

### Prerequisites

- Node.js version compatible with the project's Vite version.
- NPM
- Git

### 1. Clone the Repository

```
git clone https://github.com/riteshgupta0082/nextops-frontend.git
cd nextops-frontend
```

### 2. Install Dependencies

```
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the project root directory.

```
VITE_API_BASE_URL=http://<YOUR_QUERY_SERVICE_PUBLIC_IP>:8000
VITE_COPILOT_API_BASE_URL=http://<YOUR_COPILOT_PUBLIC_IP>:8002
```

Replace the placeholders with the actual backend service IP addresses.

### 4. Start Development Server

```
npm run dev
```

### 5. Create Production Build

```
npm run build
```

The production-ready static files will be generated inside the `dist/` directory.

### 6. Preview Production Build

```
npm run preview
```

## ☁️ Azure VM Deployment

The frontend application is hosted on an Ubuntu Linux Virtual Machine using Nginx as a static web server.

### 1. Configure Network Access

Allow the following inbound ports in the Azure Network Security Group:

| Port | Protocol | Purpose     |
| ---- | -------- | ----------- |
| 22   | TCP      | SSH access  |
| 80   | TCP      | HTTP access |

### 2. Connect to Azure Linux VM

```
ssh azureuser@<VM_PUBLIC_IP>
```

### 3. Install Node.js and NPM

Install a Node.js version compatible with the project's Vite version.

Verify installation:

```
node -v
npm -v
```

### 4. Clone the Repository

```
git clone https://github.com/riteshgupta0082/nextops-frontend.git
cd nextops-frontend
```

### 5. Configure Environment Variables

Create the `.env` file and configure the backend API endpoints.

```
VITE_API_BASE_URL=http://<YOUR_QUERY_SERVICE_PUBLIC_IP>:8000
VITE_COPILOT_API_BASE_URL=http://<YOUR_COPILOT_PUBLIC_IP>:8002
```

### 6. Install Dependencies and Build

```
npm install
npm run build
```

### 7. Install and Start Nginx

```
sudo apt update
sudo apt install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx
```

### 8. Deploy Frontend Build

Copy the generated production files to the Nginx web directory.

```
sudo cp -r dist/. /var/www/html/
```

Set appropriate ownership and permissions if required.

```
sudo chown -R www-data:www-data /var/www/html
```

The frontend can then be accessed through:

```
http://<VM_PUBLIC_IP>
```

## 🔄 Azure DevOps CI/CD Pipeline

The project uses Azure DevOps YAML pipelines to automate frontend build and deployment.

The pipeline consists of two stages:

### Build Stage

- Checkout frontend source code from GitHub.
- Install dependencies using `npm install`.
- Build the React application using `npm run build`.
- Publish the generated `dist/` directory as the `nextops-frontend` artifact.

### Deploy Stage

- Download the published build artifact.
- Connect to the Azure Linux VM through SSH.
- Copy the build files using the **Copy Files Over SSH** task.
- Deploy files to `/var/www/html`.
- Nginx serves the deployed frontend application.

### CI/CD Workflow

```
              Developer
                  |
                  v
           GitHub Repository
                  |
                  v
          Azure DevOps Pipeline
                  |
                  v
           Self-Hosted Agent
                  |
          +-------+-------+
          |               |
          v               v
      Build Stage     Deploy Stage
          |               |
          v               v
     npm install     Download Artifact
          |               |
          v               v
      npm build      Copy Files Over SSH
          |               |
          v               v
    Publish Artifact  Azure Linux VM
                          |
                          v
                         Nginx
                          |
                          v
                    /var/www/html
                          |
                          v
                  NextOps Dashboard
```

## 🔐 Security Best Practices

- Store sensitive credentials in Azure DevOps secret variables.
- Do not commit `.env` files or API credentials to GitHub.
- Use SSH key-based authentication for VM access.
- Restrict inbound network access through Azure Network Security Groups.
- Use HTTPS in production.
- Keep frontend dependencies updated.
- Configure backend CORS policies appropriately.

## 📌 Deployment Architecture

**Source Code:** GitHub\
**CI/CD Platform:** Azure DevOps\
**Build Environment:** Self-Hosted Agent\
**Build Output:** `dist/`\
**Deployment Target:** Azure Ubuntu Linux VM\
**Web Server:** Nginx\
**Web Directory:** `/var/www/html`

---

