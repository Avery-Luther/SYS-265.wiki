In this project I used Docker to quickly make a Mongo database with a Mongo Express web front-end. MongoDB is an open source, JSON-based database software. This is very useful as it makes it very easy to import data into a script or program. Here were the broad steps to creating the database assuming that you have Docker and Docker Compose installed:
* Create and write a compose.yaml file to install the MongoDB and Mongo Express images, and set their appropriate environment variables.
* Use docker-compose to install and run the images.
* Connect to the server through the web interface.
* Profit.
## Creating compose.yaml
Use Vim to create a file called compose.yaml. In that file, paste the following config into the: <br>
`

`