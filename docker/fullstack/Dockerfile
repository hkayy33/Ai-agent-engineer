
FROM base-env:latest

USER root

# Install .NET 9 from Ubuntu's backports repository
RUN apt-get update \
    && apt-get install -y software-properties-common \
    && add-apt-repository -y ppa:dotnet/backports \
    && apt-get update \
    && apt-get install -y dotnet-sdk-9.0 \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /workspace

USER engineer

CMD ["codex"]
