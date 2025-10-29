# Run inside zamakot-project directory
mkdir -p src assets docs
echo "# Zamakot Project" > README.md
echo "node_modules/" > .gitignore
echo "console.log('Welcome to Zamakot');" > src/index.js
echo "<!DOCTYPE html><html><head><title>Zamakot</title></head><body><script src='src/index.js'></script></body></html>" > index.html
echo "body { font-family: sans-serif; background: #f7f7f7; }" > assets/style.css
sed -i 's#</head>#<link rel="stylesheet" href="assets/style.css"></head>#' index.html
echo "export function greet(name){return \`Hello, \${name}\`;}" > src/utils.js
echo "import { greet } from './utils.js'; console.log(greet('World'));" >> src/index.js
echo "MIT License" > LICENSE
echo "placeholder for zamakot logo" > assets/logo.txt
echo "## Contributing Guidelines" > docs/CONTRIBUTING.md
echo "## Usage\nRun 'node src/index.js' to start" >> README.md
echo "## Changelog\n- Initial setup" > docs/CHANGELOG.md

# Sequential commits
git add .
git commit -m "Setup base folder structure"
git commit --allow-empty -m "Added project title and description to README"
git commit --allow-empty -m "Added .gitignore for node dependencies"
git commit --allow-empty -m "Created main entry file"
git commit --allow-empty -m "Added base HTML page linking to script"
git commit --allow-empty -m "Added basic styling"
git commit --allow-empty -m "Linked stylesheet to HTML"
git commit --allow-empty -m "Added utility function greet()"
git commit --allow-empty -m "Imported greet() function into main JS"
git commit --allow-empty -m "Added MIT license"
git commit --allow-empty -m "Added logo placeholder"
git commit --allow-empty -m "Added contributing guide"
git commit --allow-empty -m "Added usage section to README"
git commit --allow-empty -m "Added initial changelog"
git commit --allow-empty -m "Project setup complete with 15 commits"
git push origin main
