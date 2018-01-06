Welcome to the REST-services-SpringBoot wiki!

Let's create a REST service for a  “Member” service so that we can easily:
 -- Create a new member
 -- Read an existing member
 -- Update an existing member
 -- Delete member(s) which are no longer used
 -- List existing members
No frontend, only REST services are needed
we will use Curls commands  to call the service.
# ----------------------------------------***------------------
Criterias:

Member attributs are:
 id 
 First name
 Last name
 Date of birth
 Postal code (ZIP)
# ---------------------------------------***----------------------
steps:

1. Accepts JSON or XML
2. Response in JSON or XML
3. Input validation
4. Error handling via HTTP status code and specific message constraints
5. Data storage: (in memory) database (derby)
# --------------------------------------***----------------------
Evironment and tools
IDE: eclipse
Dependecy: Maven
JDK8/JDK9
# ------------------------**---------------------------------------
Sample:
Use curl commands for queries, for instance:   

# 1.  create some members:

curl -H "Content-Type: application/json" -X POST -d '{"firstName":"Antonio","lastName":"Mabiala", "dateOfBirth": "2000-10-10", "postalCode":"76308"}' \http://localhost:8080/task/createMember
-------------------------------------------------------------------------------------
# 2 check inserted members
curl -H "Content-Type: application/json" -X GET http://localhost:8080/task/getAll

----------------------------------------------------------------------------------------

# 3. read member with ID 1
curl -H "Content-Type: application/json" -X GET http://localhost:8080/task/getMember/1

---------------------------------------------------------------------------------------

# 4. update member with ID 1

curl -H "Content-Type: application/json" -X PUT -d '{"firstName":"Jose Eduardo","lastName":"dos Santos", "dateOfBirth": "1866-06-06", "postalCode":"00000"}' \http://localhost:8080/task/updateMember/1

-------------------------------------------------------------------------------------

#5. delete a member by ID
curl -H "Content-Type: application/json" -X DELETE http://localhost:8080/task/deleteMember/1

#6. delete all members
curl -H "Content-Type: application/json" -X DELETE http://localhost:8080/task/deleteAll
---------------------------------------------------------------------------------
Using an IDE:

1. import the project as maven project and run.

2. Use and external RestClient to query the URLs
---------------------------------------------------------------------------------




