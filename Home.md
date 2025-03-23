# Fix
Install nvm_setup.exe first. We need to use node 16. 
```bash
nvm install 16
nvm use 16
```

After setting up to use node version as 16, install necessary modules. 

```bash
npm install
```

Open node_modules\require-dir\index

Replace with 
```javascript
    // again protect against enumerable object prototype extensions:
    if (!Object.prototype.hasOwnProperty.call(require.extensions, ext)) {
        continue;
    }
```
Copy 'asset' data and then run  

```bash
npm run-script gulp
```
