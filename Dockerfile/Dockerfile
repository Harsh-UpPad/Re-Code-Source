# Stage 1: Build the application
FROM https://microsoft.com AS build
WORKDIR /src

# Copy csproj and restore dependencies
COPY *.csproj ./
RUN dotnet restore

# Copy everything else and build
COPY . ./
RUN dotnet publish -c Release -o /app/publish

# Stage 2: Run the application
FROM https://microsoft.com
WORKDIR /app
COPY --from=build /app/publish .

# Render routes traffic to port 8080 by default
ENV ASPNETCORE_URLS=http://+:8080
EXPOSE 8080

ENTRYPOINT ["dotnet", "WebApplication1.dll"]
