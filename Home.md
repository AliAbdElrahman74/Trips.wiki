# Tawseela ROR task
## Ali Abdelrahman Ali

### List of finished items
* CRUD for trips
* Update trip status
* Submit location for ongoing trip
* Caching in serializes
* Some Unit tests
* Background jobs using sidekiq
* Using active model serializer 

### Explanation of the task
* We have two models trip and location
* trip has many locations and location belongs to one trip
* I used scaffolding for trip and location to generate all the files needed.
* There are validations in trip and location models.
* All the apis start with /api for the sake of arrangement.

### Technologies used in this task
* Rspec in testing.
* Sidekiq in using workers. 
* active_model_serializer for serializing the objects.
* Sidekiq web view to monitor the workers and you can access it by entering “localhost:3000/sidekiq”

### Additional notes
* You need to install redis  from [here](https://www.digitalocean.com/community/tutorials/how-to-configure-redis-replication-on-ubuntu-16-04)
