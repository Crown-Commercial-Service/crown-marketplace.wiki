Before starting this process, both redis and sidekiq need to be running and can be done so by running the following commands:

``` redis-server```

``` bundle exec sidekiq```

Place the following files in the ```storage/management_consultancy/current_data/input``` folder, with these names:

* Suppliers.xlsx
* Service offerings.xlsx
* Regional offerings.xlsx
* rate_cards.xlsx

Run the following command:

``` rake mc:data```

Once completed, that will produce a file named ```data.json``` in the ```storage/management_consultancy/current_data/output``` folder.

Go to the following url ```0.0.0.0:3000/management-consultancy/admin/uploads```

Click on ```Create a new data upload```

Attach the data.json file

Within a few minutes the status on the upload should change from ```In progress``` to ```Uploaded``` at which point the supplier data should now be uploaded and ready to use.