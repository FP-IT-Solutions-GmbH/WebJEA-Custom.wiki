![image](https://user-images.githubusercontent.com/100138349/186898588-c6bd7304-cd0e-4ba9-b1a1-d43a87a4301d.png)


***

In this example, the first DropdownList is prefilled by the PowershellScript "FPIT_Commands.ps1". It contains all AD-Groups inside the domain.

As soon as we select a Group inside the first DropdownList it triggers a Funtion to fill the second DropdownList with alle the Users from that Group.

We accomplish this by grouping both fields so the second DropdownList knows that it waits for Data from the first. It is also possible to group a third DropDownList that is waiting on Data from the second List.
In this case we fill the third field with all groups the selected User from the second field is a member of.


***

**How to do this:**

**1. Create the Dropdown Listboxes**


![image](https://user-images.githubusercontent.com/100138349/186900301-6f35c05d-6b7d-4ee4-b085-d185ae9f7af9.png)

**2. Create the Parameter ".FORMGROUP" in the Commentsection of the Script**


![image](https://user-images.githubusercontent.com/100138349/186900486-57bd15fb-0604-40fd-b711-bfa9b96933da.png)

Hint: The Field "FPITLB100" is waiting for "FPITLB020" and the Field "FPITLB021" is waiting for Date from "FPITLB100"


**3. Create the corresponding Functions inside "FPIT_Commands.ps1"**

![image](https://user-images.githubusercontent.com/100138349/186902217-d3ff8546-f9c5-4a14-b2ac-a74fba4ebe30.png)


***


> All Items inside the DropDown Fields are cached as long as no new selection has been made and the fields need to be filled again.