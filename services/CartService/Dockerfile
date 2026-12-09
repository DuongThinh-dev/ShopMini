
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src

COPY services/CartService/CartService.csproj services/CartService/
RUN dotnet restore services/CartService/CartService.csproj

COPY services/CartService/ services/CartService/
RUN dotnet publish services/CartService/CartService.csproj -c Release -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:9.0
WORKDIR /app
COPY --from=build /app/publish .
ENV ASPNETCORE_URLS=http://+:8080
EXPOSE 8080
ENTRYPOINT ["dotnet", "CartService.dll"]
