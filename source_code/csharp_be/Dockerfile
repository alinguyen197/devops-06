FROM mcr.microsoft.com/dotnet/sdk:10.0-alpine AS builder
WORKDIR /app


# tải thư viện mang qua file cần thiết
COPY csharp-be.csproj .
RUN dotnet restore

# build source ngôn ngữ
COPY . .
# -c : config

RUN dotnet publish -c Release -o /app/dist --no-restore


FROM mcr.microsoft.com/dotnet/sdk:10.0-alpine AS runner

WORKDIR /app
COPY --from=builder /app/dist .

CMD ["dotnet", "csharp-be.dll"]

# docker build -t csharp-image .
# docker run --name csharp-container -d -p 8002:8080 --env-file=.env csharp-image
