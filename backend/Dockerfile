# ----- Build stage -----
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src

# Copy everything in backend directory
COPY . .

# Restore + build
RUN dotnet restore ./DockerfileOptimizer.Api/DockerfileOptimizer.Api.csproj
RUN dotnet publish ./DockerfileOptimizer.Api/DockerfileOptimizer.Api.csproj -c Release -o /out

# ----- Runtime stage -----
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS runtime
WORKDIR /app

COPY --from=build /out ./

ENTRYPOINT ["dotnet", "DockerfileOptimizer.Api.dll"]
