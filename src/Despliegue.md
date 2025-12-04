Se ha implementado un workflow de GitHub Actions que automatiza:

1. Construcción de la imagen Docker a partir del `Dockerfile`
2. Publicación automática en Docker Hub
3. Versionado con tags `latest` y SHA del commit

### Archivo del Workflow

**Ubicación**: `.github/workflows/docker-publish.yml`

```yaml
name: Build and Push Docker Image

on:
  push:
    branches: [ master ]
  pull_request:
    branches: [ master ]
  workflow_dispatch:

env:
  IMAGE_NAME: springboot-crud-app
```
### Proceso de Build

1. **Checkout**: GitHub Actions clona el repositorio
2. **Docker Buildx**: Configura el entorno de construcción
3. **Login**: Se autentica con Docker Hub usando los secretos
4. **Metadata**: Genera los tags automáticamente:
   - `usuario/springboot-crud-app:latest`
   - `usuario/springboot-crud-app:<sha-commit>`
5. **Build & Push**: Construye la imagen usando el `Dockerfile` multi-stage y la publica

Una vez ejecutado el workflow exitosamente, la imagen estará disponible en Docker Hub:

### URL de la imagen:

docker.io/<Fjrg0309>/springboot-crud-app:latest