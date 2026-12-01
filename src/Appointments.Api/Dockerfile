# --- Build stage ---
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Copy csproj first and restore separately so Docker can cache this layer
# and skip it on rebuilds where only source files changed.
# The runtime identifier + ReadyToRun must be set at restore time too, so the
# ReadyToRun compiler package is downloaded here.
COPY Appointments.Api.csproj .
RUN dotnet restore -r linux-x64 -p:PublishReadyToRun=true

COPY . .
# ReadyToRun: precompiles the app to native code at build time, so the container
# does much less JIT work when it starts (faster cold starts after scale-to-zero).
RUN dotnet publish -c Release -o /app/publish --no-restore \
    -r linux-x64 --self-contained false -p:PublishReadyToRun=true

# --- Runtime stage ---
# "Chiseled" = Ubuntu image stripped down to only what .NET needs: no shell, no
# package manager. Much smaller (faster to pull on a cold start) and a smaller
# attack surface. The "-extra" variant keeps ICU (globalization, needed by
# SqlClient) and tzdata (the salon's time zone in BusinessOptions).
FROM mcr.microsoft.com/dotnet/aspnet:8.0-jammy-chiseled-extra AS runtime
WORKDIR /app

COPY --from=build /app/publish .

# Chiseled images already include a non-root user; APP_UID comes from the base image.
USER $APP_UID

ENV ASPNETCORE_URLS=http://+:8080
EXPOSE 8080

ENTRYPOINT ["dotnet", "Appointments.Api.dll"]
