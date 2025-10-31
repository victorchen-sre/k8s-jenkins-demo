FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base                                
WORKDIR /app
EXPOSE 8080
 
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY . .
RUN dotnet restore && dotnet build -c Release --no-restore
 
FROM build AS publish
RUN dotnet publish -c Release -o /app/publish --no-restore
 
FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet, "dotnet-app.dll"]
~                                           
