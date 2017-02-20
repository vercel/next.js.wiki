This error usually occurred when a user tries to navigate some pages which there's a new deployment is happening. Here's how this error could happen.

1) We've deployed v1 and the user has loaded an app with v1
2) Now we've deployed v2 and v1 is no longer available
3) User is navigating to a new page in this page 
4) Now app is asking for the that page with the version "v1"
5) Since our app is in "v2" and it doesn't know about "v1"
6) Then it'll throw an error