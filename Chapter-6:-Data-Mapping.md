What do all these fields mean?

* Id: The prop's name, for example, DogName and HP.
* Cache: True: Save this prop into Redis
* Desc: A short description for this prop, for the designer to easily remember the meaning of this prop.
* Force:
* Private: True: Update data to the client when property changed.
* Public: True: Update data to the clients who near the object (in the view area) when the data changed.
* Ref: True: Reference to another property (please set to false before you know NF deeply)
* Save: True: Save this prop to Mysql or other databases.
* Type: The type of this prop, such as int, float, string, object, vector2, vector3
* Upload: Allow the client to upload prop's data to the server and override the server's data.