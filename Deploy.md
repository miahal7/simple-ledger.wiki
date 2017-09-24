### Docker is used to manage deployments

1. Build Meteor project: 
`meteor build --directory . --architecture os.linux.x86_64 --mobile-settings settings.json --server http://simple-ledger.com`

2. Build Docker image:
`docker image build --rm -t <username>/<image>:<version> .`

3. Push Docker image to Docker Hub:
`docker push <username>/<image>:<version>`

4a. If docker-compose.yml has been edited then push to github.
4b. ssh (not root) to server and git pull (only really need docker-compose.yml)

5. `docker-compose up`

### Next Steps

1. Set up docker swarm

2. Automate the deploy process (Jenkins)
