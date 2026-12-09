
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src

COPY services/UserService/UserService.csproj services/UserService/
RUN dotnet restore services/UserService/UserService.csproj

COPY services/UserService/ services/UserService/
RUN dotnet publish services/UserService/UserService.csproj -c Release -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:9.0
WORKDIR /app
COPY --from=build /app/publish .
ENV ASPNETCORE_URLS=http://+:8080
EXPOSE 8080
ENTRYPOINT ["dotnet", "UserService.dll"]
