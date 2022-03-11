The concept library API allows programmatic interaction with code lists so that they can be directly used in queries, statistical scripts, etc. 

The API tab allows for the following uses:
1. The User can export the code list of a concept or a working set.
2. The User can search for concepts/working sets and get details data:
- For either the live(latest) version or a specific historical version.
In order to do this the User will need to specify the id/version number as follows:


![image2021-10-26_13-48-5](https://user-images.githubusercontent.com/25940388/157881249-feabdbf0-0d8d-4307-a585-549216e73b06.png)
![image2021-10-26_13-48-47](https://user-images.githubusercontent.com/25940388/157881350-b3131e77-8db3-4422-a453-9deb043f4cab.png)
![image2021-10-26_13-50-2](https://user-images.githubusercontent.com/25940388/157881412-50f7e2bc-b1bb-4ae3-ba14-5925a7092bbb.png)
![image2021-10-26_13-54-45](https://user-images.githubusercontent.com/25940388/157881526-1d2f71e6-13b1-4aeb-b495-068fab73274d.png)
![image2021-10-26_13-56-39](https://user-images.githubusercontent.com/25940388/157881626-d9d45333-89f0-42ed-a8fb-2732db633564.png)
![api-2](https://user-images.githubusercontent.com/25940388/157881757-c6871f67-a5a1-4ff2-b251-b3f2231ac177.png)

2. System Admin can use API to create/update concepts/working sets through submitting JSON objects. In the future, if required this could be extended to all users.

3. Other API endpoints are used internally by the application e.g. to search for concepts/tags use /api/concepts, /api/tags.
## Exporting Code List via CSV
**Please note, if exporting via .csv data may be lost when viewing via Excel.** This is a fault with how Excel formats .csv and not with the data itself. We would advise either importing to Excel via the import wizard or, where possible, to use a specialised .csv tool or text editor to view the data.