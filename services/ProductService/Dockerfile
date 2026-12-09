
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src

COPY services/ProductService/ProductService.csproj services/ProductService/
RUN dotnet restore services/ProductService/ProductService.csproj

COPY services/ProductService/ services/ProductService/
RUN dotnet publish services/ProductService/ProductService.csproj -c Release -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:9.0
WORKDIR /app
COPY --from=build /app/publish .
ENV ASPNETCORE_URLS=http://+:8080
EXPOSE 8080
ENTRYPOINT ["dotnet", "ProductService.dll"]
