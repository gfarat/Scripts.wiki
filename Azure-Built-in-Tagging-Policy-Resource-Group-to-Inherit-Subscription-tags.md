Ensure your Azure Resource groups are tagged with the Tag from Subscription

Go to Policy

And Click on Definitions

![image](https://user-images.githubusercontent.com/55545933/210785256-03cf7d83-52aa-4f67-be9d-0ce19f0d3c57.png)

Search for Inherit a tag from the Subscription

![image](https://user-images.githubusercontent.com/55545933/210785287-f343b290-cb8c-465a-8303-874478cce38e.png)

Currently this only works for Resources. In order to set it to work for Subscriptions it needs updating.

click on the Subscription and then Duplicate definition

![image](https://user-images.githubusercontent.com/55545933/210785341-44be60a2-4987-4646-8b41-cc0f141b962a.png)

![image](https://user-images.githubusercontent.com/55545933/210785356-180bd6e2-359f-44fe-929e-fddf24dbcf96.png)

The Definition location has been set to a subscription but you can also set it to a Management Group

{  “mode”: “Indexed”,

In the Script, the mode is set to Indexed. this needs changing to All

{  “mode”: “All”,

![image](https://user-images.githubusercontent.com/55545933/210785444-0684b4d3-7fb2-4e8b-8a34-f3b4bc6d6aab.png)

And Save the new custom Policy

Once you have a New customer definition, we can assign it. Go back to the top of Policy and and click on Assignments

![image](https://user-images.githubusercontent.com/55545933/210785505-d515537a-f920-4409-8c55-2031e48d2da3.png)

Time to assign a new Policy

![image](https://user-images.githubusercontent.com/55545933/210785540-ca4394a8-5229-453a-95ce-bdc5417b2654.png)

![image](https://user-images.githubusercontent.com/55545933/210785568-6a1ec209-26a6-4ce6-934c-a796858c49fb.png)

No Need to select a Resource group because they haven’t been created yet and this applies to all resource groups that have yet to be created

![image](https://user-images.githubusercontent.com/55545933/210785595-56ae24bd-f5b3-4594-b0eb-eaf7a4a27d97.png)

Choose Inherit a tag from the subscription if missing (Resource Group) which is the new custom policy

![image](https://user-images.githubusercontent.com/55545933/210785796-25a1de1b-e70c-4e40-b326-30aebee2e692.png)

The Assignment Name has been changed to include the tag

![image](https://user-images.githubusercontent.com/55545933/210785883-44933d7f-33ad-4482-b34c-b0c3f35e36a9.png)

And the tag name is added as a parameter. Ensure that the Tag matches the tag in the subscription

![image](https://user-images.githubusercontent.com/55545933/210785976-a917b63d-8ba6-47de-8d9f-23a13216f711.png)

We need a Managed Identity because this has a modify effect

Then go to Review + Create and Create

Test the New Modify Policy


Credits: https://debbiesmspowerbiazureblog.home.blog/2020/05/05/azure-built-in-tagging-policy-resource-group-to-inherit-subscription-tags/
