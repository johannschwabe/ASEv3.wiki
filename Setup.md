Starting the services is simple. 
But on the first installation, not only the services need to be build & started but also the data needs to be added. 
If a newer or a more cleaned up dataset, following the same schema, is available, the system will of course work with this too. 

### Running the application

You need to have the current version of Docker and MySQL installed on your machine.
You can install MySQL on macOS using homebrew: ``brew install mysql``.

Make sure Docker is running.

1. Clone or download the code.


2. Add the ``.env.local`` file, containing the Google Maps API key to the sub-folder ``frontend`` (already done in the submitted zip).


3. Open the folder (``ASEv3``, ``ASEv3-1.0`` or similar) in your Terminal or Command Prompt.


4. Run ``scripts/build.sh`` (or for macOS: ``sh scripts/build.sh``) and wait until all services started.


5. Run

   ``mysql -h localhost -P 8585 --protocol TCP -u db_user -pdb_user_pass app_db < data/app_db-_localhost_8585_airbnbdb.sql``

   ``mysql -h localhost -P 8686 --protocol TCP -u db_user -pdb_user_pass app_db < data/app_db-_localhost_8686_salesdb.sql``

   to setup the databases.


6. Quit the application (ctrl + C).


7. Restart the application by running ``docker-compose up``.


8. Open the Web-App in your browser (http://localhost:8181).

*It is possible, after starting the application (in step 4), that some services
('airbnbapi', 'salesapi') crash. This is no problem as long as the two database-services
('airbnbdb', 'salesdb') are running. You have to restart the application (in step 6 and 7) anyways.*
*The current setup is expected to run on the local host only.*
