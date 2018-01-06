Welcome to the REST-services-SpringBoot wiki!

Let's create a REST service for a  “Member” service so that we can easily:
 -- Create a new member
 -- Read an existing member
 -- Update an existing member
 -- Delete member(s) which are no longer used
 -- List existing members
No frontend, only REST services are needed
we will use Curls commands  to call the service.
# ----------------------------------------***------------------------
Criterias:

Member attributs are:
 id 
 First name
 Last name
 Date of birth
 Postal code (ZIP)
# ---------------------------------------***-------------------------
steps:

1. Accepts JSON or XML
2. Response in JSON or XML
3. Input validation
4. Error handling via HTTP status code and specific message constraints
5. Data storage: (in memory) database (derby)
# --------------------------------------***---------------------------
Evironment and tools
IDE: eclipse
Dependecy: Maven
JDK8/JDK9


