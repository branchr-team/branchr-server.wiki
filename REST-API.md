
**[TODO]** Log-in
**[TODO]** Handle whether a user is logged in or not
**[TODO]** Saving / persisting to db

### Home

`/explore?sort=<'recent'-or-'popular'-or-'random'>`



___
### Content-engine feed

`/explore?content-engine=<mongodb-content-engine-id>&sort=<'recent'-or-'popular'-or-'random'>``

___
### User profile

`/explore?user=<mongodb-user-id>` 

___
### Developer tools

##### Creating a new content-engine:

`/develop?content-engine=new`

**[TODO]**

##### Accessing an existing content-engine: 

`/develop?content-engine=<mongodb-content-engine-id>`

	{
		"content-engine" : {
			"_id" : <mongodb-content-engine-id>,
			"title" : <developer-provided-string>,
			"inputs" : [
				<input-type>,
				...
				<input-type>
			],
			"developer" : {
				"username" : <user-chosen-string>,
				"_id" : <mongodb-user-id>
			},
			"parent" : <mongodb-content-engine-id>,
			"code" : {
		        "configure" : <developer-provided-code>,
		        "html" : <developer-provided-code>,
		        "css" : <developer-provided-code>,
		        "javascript" : <developer-provided-code>
		     }
		}
	}

___

### Contribute

##### Creating a new contribution:

**[TODO]**

`/contribute?contribution=new`

##### Accessing a saved contribution:

`/contribute?contribution=<mongodb-contribution-id>`

	{
		"content-engine" : {
			"_id" : <mongodb-content-engine-id>,
			"title" : <developer-provided-string>,
			"inputs" : [
				<input-type>,
				...
				<input-type>
			],
			"developer" : {
				"username" : <user-chosen-string>,
				"_id" : <mongodb-user-id>
			},
			"parent" : <mongodb-content-engine-id>,
			"code" : {
		        "configure" : <developer-provided-code>,
		        "html" : <developer-provided-code>,
		        "css" : <developer-provided-code>,
		        "javascript" : <developer-provided-code>
		     }
		},
		"contribution" : {
	        "_id" : <mongodb-contribution-id>,
	        "contributor" : <mongodb-user-id>,
	        "title" : <contributor-provided-string>,
	        "content-engine" : <mongodb-content-engine-id>,
	        "likes" : [
				<user-id-1>,
				...
				<user-id-n>
			],
	        "sources" : [
                <developer-provided-string-1>,
                ...
                <developer-provided-string-2>
            ],
	        "inputs" : [
	            { 
	                "type" : <type-identifier>,
	                "name" : <developer-provided-name>,
	                "value" : <contributor-provided-value>
	            },
	            ...
	            { 
	                "type" : <type-identifier>,
	                "name" : <developer-provided-name>,
	                "value" : <contributor-provided-value>
	            }
          ]
	    }
	}

___