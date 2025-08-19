echo "# Kubernetes Multi-Node Cluster with Ingress
This project demonstrates a Kubernetes cluster (using Kind) with:
- Multi-node setup (1 control-plane + 2 workers)
- Postgres database
- API service
- Ingress NGINX to expose the API at http://api.localdev.me

## Steps to run
\`\`\`bash
kind create cluster --config kind-cluster.yaml
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
kubectl apply -f postgres.yaml
kubectl apply -f api.yaml
kubectl apply -f ingress.yaml
curl -H \"Host: api.localdev.me\" http://127.0.0.1/
\`\`\`

Expected output:
\`\`\`
Hello from API
\`\`\`
" > README.md

<img width="1440" height="900" alt="Screenshot 2025-08-18 at 11 48 38 PM" src="https://github.com/user-attachments/assets/9321f42d-2dee-4515-9acb-6ba05400e920" />
