## Welcome to the product-lookup-api wiki!

## Clones
Here are the steps to test the lookup api and frontend by cloning the repos:
1. Clone [Lookup API](https://github.com/shrivardhan92/product-lookup-api.git)
2. run `yarn` to install the dependencies
3. run `yarn start` to start up the API. Output should be similar to [this](https://github.com/shrivardhan92/wiki-repo/blob/master/images/yarn-start.PNG)
4. Next, clone [React Frontend](https://github.com/shrivardhan92/product-lookup-frontend.git)
5. run `npm install` to install the dependencies
6. run `npm start` to start the frontend. Output should be similar to [this](https://github.com/shrivardhan92/wiki-repo/blob/master/images/npm-start.PNG)

## Docker
Here are the steps to test the lookup api and frontend using docker-compose:
1. Download this [docker-compose.yml](https://gist.github.com/shrivardhan92/85ed6638b72336fcd038f9f41c836703)
2. cd to the folder containing the compose file 
3. `docker-compose build`
4. `docker-compose up -d`

Check if the containers are running using `docker ps`
![docker ps](https://github.com/shrivardhan92/wiki-repo/blob/master/images/dockerPS.PNG)

The above commands sets up the following:
1. Lookup Api runs at [localhost:3030](http://localhost:3030)
2. Frontend runs at [localhost:9000](http://localhost:9000)


Useful Links in the application:
1. [Swagger Doc](http://localhost:3030/documentation)
2. [Raw JSON Output](http://localhost:3030/hapi-starter-kit/api/1.0/getItemsByKeyword?keyword=backpack)
3. [Ping](http://localhost:3030/ping)
4. [React Frontend](http://localhost:9000/)

## Note
 Please note that the React Frontend requires the Porduct Lookup API to be up and running



