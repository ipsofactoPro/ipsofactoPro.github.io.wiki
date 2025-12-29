export GITHUB_TOKEN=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
docker run \
  -e STATE_URL="https://raw.githubusercontent.com/lucianoCircelli/treeStructure-alibisP3/032b4de684a6c47af50f4aaac02ffaaea9daf7f3/src/xxxTreeStructure.App/state.json" \
  -e RESOURCE_API_URL="https://api.example.com/" \
  -e GITHUB_TOKEN="$GITHUB_TOKEN" \
  xxx-tree:latest

I create in ipsofactoPro.github.io > Settings > environment > xxxTreeStructure
I think environment is a repo inside 

RESOURCE_API_URL="https://api.example.com/" \

RESOURCE_API_URL="https://ipsofactoPro.github.io/xxxTreeStructure/state.json/"

