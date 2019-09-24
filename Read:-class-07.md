*URLs* Tell us the name of the host we want to communicate with, but the action that used on the hosts is done via HTTP verbs. There are several actions that a client would like the host to perform. HTTP has formalized on a few that capture the essentials that are universally applicable for all kinds of applications.

These request verbs are:

*GET: fetch an existing resource. The URL contains all the necessary information the server needs to locate and return the resource.

*POST: create a new resource. POST requests usually carry a payload that specifies the data for the new resource.

*PUT: update an existing resource. The payload may contain the updated data for the resource.

*DELETE: delete an existing resource.

These verbs are the most frequently used. PUT and DELETE are sometimes considered specialized versions of the POST verb, and they may be packaged as POST requests with the payload containing the exact action: create, update or delete.