# Jenkins CI/CD Pipeline -> Minikube (Kubernetes)

Deploy a **.Net 8 Web API** via **Jenkins Pipeline** to **Minikube**.

##Pipeline Stages
1. Build Docker image
2. Push to Minikube registry
3. Deploy to Kubernetes

## Run Pipeline
```bash
# In Jenkins -> New Item -> Pipeline -> Paste Jenkinsfile

Victor Chen -RHCE in progress (Dec 2025_ - SRE

### `app/dotnet-app/Program.cs`

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/", () => "Hellow from .NET 8 + Jenkins + K8s!");

app.Run();
