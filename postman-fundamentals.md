 # Postman
 post man is a comprehensive API development platform that helps you to organize and document your work across the entire API life cycle. at its core , it allows client application to send requests to API server and receive response, which is the fundamental way to communication between applications. while its primary use is http but it also supports other protocols like GraphQL, gRPC,and WebSocket.

 ## Workspaces
 It is a top level container where you organize all your related work and collabarate with teamates. It contains collections, environments,mock servers, and other elements.

***Types of Workspaces :*** you can create workspace for yourself, for team or for your organization, partner workspace for collabarate with external partners.

**Collabaration:** when your work in shared workspaces, your edits sync with other members.

**Default workspace:** when you open the postman you land in defaulf internal workspace.

## Collections

collections is set of related saved api requests together. think like the project folder for your api endpoints.

**Contents:** Beyond just the requests, a collection can store saved responses, authorization details, parameters, headers, request bodies, tests, and settings for each endpoint.

**Organization:** You can group requests into folders and subfolders to match your API project's structure. Teams often organize collections by API, service, or user workflow.

**Purpose:** Collections serve as both a working request library and an executable record of how an API is expected to behave, making them highly reusable.

## Creating API Requests
a request is action you ask api to perform an operation. when creating API requests you need method, url and sometimes body or headers.

## HTTP Methods
The request method indicates the action you want the API to perform. The most common methods map to standard data operations CRUD.

## Headers
provides the metadata for the request. in post man you add headers in key value pairs. they are crucial to tell the server how to process the request.

common ones are content-type, authorization etc.,

## Query Parameters
Query parameters are used to filter, sort, search, or paginate data. They are appended to the end of the URL after a ? and are formatted as key-value pairs separated by &.

## Path Parameters
Path parameters are part of the URL path itself and are used to identify a specific resource. They are referenced using placeholders preceded by a colon (:).

## Request Body
The request body carries the actual data payload you want to send to the server. It is typically used with POST, PUT, and PATCH requests when you need to add or update structured data.

 
