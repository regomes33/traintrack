# Setup Guide

## Local Development

### 1. Clone
\`\`\`bash
git clone <your-repo>
cd traintrack
npm install
\`\`\`

### 2. Configure Firebase
\`\`\`bash
cp .env.example .env
# Edit with your Firebase credentials
\`\`\`

### 3. Run Web
\`\`\`bash
cd packages/web
npm run dev
\`\`\`

### 4. Run Mobile
\`\`\`bash
cd packages/mobile
npm start
\`\`\`

## More Information

See [README.md](../README.md) for full documentation.
