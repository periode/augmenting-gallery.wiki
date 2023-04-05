# Collaborating with Unity

Unity has an integrated a system called **Plastic SCM**, which is loosely modeled on [git](https://git-scm.com/), insofar as it has the concepts of:
- *check in* changes (uploading them to the cloud)
- *update* workspace (downloading them from the cloud)


## Getting started

### In the Unity Editor

You need to:
- log in to a Unity Account
- click on `Window > Plastic SCM`
- click on `Create Workspace`
- choose a name, or keep the default one, and select branching/merging, and the ability to push/pull
- click `Checkin changes` to upload your files
- click the cog icon on the top left and select `Invite Members to Workspace`

### On the Plastic SCM website

In order to invite others to collaborate with you, you need to first invite them:
- click on `Add new user`, and add the email of your collaborator.
- click on `Members and Groups`, and then `Add Member`
- enter their email address(es) and click `Next` and then `Invite`.

then, foryour partner to access the project:

- they can safely ignore the `Install Plastic SCM` button in the email.
- open the Unity Hub and, on the top right corner, click on the drop down: `Open > Open remote project`


### Collaborate!

The users you just invited should now be able to download your Unity project from the Cloud, directly in the Unity Hub. Make sure that you **always get the most recent changes and publish your own changes** everytime you start/end a work session! The workflow is as such:

- Make a change to the project (e.g. add an asset, change something to the scene)
- Open the Plastic SCM window, `Window > Plastic SCM`
- In the `Pending changes` tab, verify that the things you've added or modified are ticked.
- Add a checkin comment in the text box below (e.g. `Added a material for the sculpture texture`), and then click on `Checkin Changes`
- On your partner's computer, they should open the Plastic SCM window, click on the `Incoming Changes` tab and click `Update Workspace`


### Further resources

- [unity learn official tutorial](https://learn.unity.com/tutorial/collaborate-with-plastic-scm#)
- [unity official manual to add users](https://support.unity.com/hc/en-us/articles/360047019112--Cloud-How-to-manage-users-and-groups-on-the-Plastic-SCM-Cloud-)
- [plastic scm official manual](https://unity.com/support-services/redeem/plastic-scm)
- [youtube video tutorial](https://www.youtube.com/watch?v=AKU7Y-xkmTw)
