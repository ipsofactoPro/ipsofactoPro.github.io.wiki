this file state.json needs to run for Docker
It is in \\wsl.localhost\Ubuntu\home\lucianocirceo\projects\xxxTreeStructure\src\xxxTreeStructure.App\state.json
This local repo is cloned in private remote GitHub https://github.com/lucianoCircelli/treeStructure-alibisP3
My state.json needs to run in public, I need a RESOURCE_API_URL="https://api.example.com/" 
For this I use URL from
https://github.com/ipsofactoPro/ipsofactoPro.github.io  --> private repo will give error
https://github.com/lucianoCircelli/lucianocircelli.github.io --> public repo

Docker builds with 
From repo root:
dotnet restore
dotnet build
dotnet run --project xxxTreeStructure.App
Git add .
Git commit
Git push
docker buildx build --platform linux/amd64 -t xxx-tree:latest .
After in Desktop Docker to import zip file from workflow remote repo
And 
export GITHUB_TOKEN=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
docker run \
  -e STATE_URL="https://raw.githubusercontent.com/lucianoCircelli/treeStructure-alibisP3/032b4de684a6c47af50f4aaac02ffaaea9daf7f3/src/xxxTreeStructure.App/state.json" \
  -e RESOURCE_API_URL="https://api.example.com/" \
  -e GITHUB_TOKEN="$GITHUB_TOKEN" \
  xxx-tree:latest
 

