Technical Analysis

1. Initial Observation

While examining the application, I identified a request containing a user identifier and a session cookie.

2. Initial Hypothesis

I suspected that the application might trust the user identifier supplied in the request without properly checking whether the authenticated user was authorized to access the requested account.

3. Testing Process

Using Burp Suite Repeater, I modified the user identifier while keeping my original session cookie unchanged.

I then resent the request and examined the server response.

4. Root Cause Analysis

The application correctly authenticated my session but failed to enforce proper authorization checks on the requested user resource.

5. Security Lesson

Authentication and authorization serve different purposes.

A valid session identifies the user, but authorization determines which resources that user is allowed to access.

6. Personal Learning

This laboratory helped me understand how a simple modification of a user-controlled parameter can expose an object-level authorization weakness.