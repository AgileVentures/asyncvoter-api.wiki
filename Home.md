Deploying in https://zeit.co/now

1. Install the CLI `npm install -g now`
2. Setup a mongo database with a user in https://mlab.com
3. Push application indicating the database URL and server port (Ignore the .env error)
`now -e MONGODB=mongodb://asyncvoter:asyncvoter@ds147537.mlab.com:47537/asyncvoter -e PORT=3000`
4. Test the service `curl https://async-voter-mxfubrghjh.now.sh/stories` (edited)
