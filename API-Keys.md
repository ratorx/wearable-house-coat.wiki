# API Keys

We don't keep API Keys in the Git repo. (Well most of us *cough* Tom *cough*).

To get the keys, you need access to the clquebec srcf folder.

## Getting the file

* Change directory to the root git directory (There should be a folder called WearableHouseCoat in it)
* Run 

     ```mkdir -p WearableHouseCoat/app/src/main/java/clquebec/com/environment/ && scp [crsid]@shell.srcf.net:clquebec/environment/Keys.java WearableHouseCoat/app/src/main/java/clquebec/com/environment/Keys.java```

* If this doesn't work, make sure you've replaced [crsid] with your actual crsid.

* If you think the command is too long, blame Tom

## Updating the file

* Delete the existing file
* Follow the instructions above
