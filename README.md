SCYLLA DB STACK SETUP 


Step 1: Clone this repository in your local system

step 2: docker-compose up -d ( run the script)

Note docker and docker compose is installed in your pc before running this 


step 3: docker-compose ps  ( verify all container in the docker-compose was created and up)


step 4: Creating some sample data inside the scylla container 


	step 4.1: Enter the ScyllaDB container
		
		docker exec -ti scylla cqlsh
	
	step 4.2: Create keyspace and Table
		
		CREATE KEYSPACE demo WITH replication = {'class': 'SimpleStrategy', 'replication_factor': 1};
	
		use demo;
		
		CREATE TABLE users (
  		id UUID PRIMARY KEY,
  		name text,
  		email text,
  		created_at timestamp
		);


	step 4.3: Insert Sample Data
	
		-- Insert some users
		INSERT INTO users (id, name, email, created_at) VALUES (uuid(), 'Alice', 'alice@example.com', toTimestamp(now()));
		INSERT INTO users (id, name, email, created_at) VALUES (uuid(), 'Bob', 'bob@example.com', toTimestamp(now()));
		INSERT INTO users (id, name, email, created_at) VALUES (uuid(), 'Charlie', 'charlie@example.com', toTimestamp(now()));



Step 5: Insert a Bash loop for 1k insert 

	for i in {1..1000}; do
  	docker exec -i scylla cqlsh -e "INSERT INTO demo.users (id, name, email, created_at) VALUES (uuid(), 'User$i', 'user$i@example.com', toTimestamp(now()));"
	done




Step 6: Read queries from host machine 

	docker exec -it scylla cqlsh -e "SELECT * FROM demo.users LIMIT 100;"



	Loop reads to see the read metrics:
	
	for i in {1..500}; do
  	docker exec -i scylla cqlsh -e "SELECT * FROM demo.users WHERE id=uuid();"
	done




	check the number of inserted rows
	
	docker exec -i scylla cqlsh -e "SELECT COUNT(*) FROM demo.users;"



step 7:  Access DBGate webUI at 
	http://localhost:8080



Step 8: Connect ScyllaDB

	Set values Like

	Connection Type: cassandra
	Server:		scylla ( if using docker internal network) or Host ip
	port: 		9042
	user:		cassandra
	password:	leave blank
	Keyspace:	demo ( or give your custom keyspace)
	display Name:	WebUI (your choice)


	now save and connect



Monitoring with Prometheus + grafana 

	use	
		localhost:9180/metrics (To view the metrix)
		localhost:9090: prometheus UI
		localhost:3000: grafana webUI


You can create custom dashboard if you are expert in these tools...

	HAPPY CODING & MONITORING WITH SCYLLA
