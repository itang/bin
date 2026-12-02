# npm

## Usage

    $ npm init
    $ npm init -y

    $ npm init @vitejs/app

    $ npm install -g npm
    $ npm install -g yarn --registry=https://registry.npmmirror.com
    $ npm install --save-dev typescript
    $ npm install --save-prod typescript

    $ npm install --save-dev @types/node
    add a types reference if you're not using modules
    /// <reference types="node" />

    $ npm run build
    $ npm start


    $ npm config set mockbin:redis redis://127.0.0.1:6379
    $ npm config list


    $ npm config set registry https://registry.npmmirror.com
    $ npm config set registry https://registry.npmjs.org


    # create vite project
    npm create vite@latest

    npm login --registry=https://registry.npmjs.org           
    
    npm config set @haishan-dev:registry https://registry.npmjs.org
    npm login --scope=@haishan-dev

    npm stage publish
