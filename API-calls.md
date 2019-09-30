## POST  
Sample `POST` request:  
```kotlin
retrofitClient.Post<PostRequestModel, PostResponseModel>()
            .setPath("api/users")
            //set headers Key-Value or HashMap
//            .setRequestHeader()
            //set url params Key-Value or HashMap
//            .setUrlParams()
            .setBody(PostRequestModel("morpheus", "leader"))
            .setResponseHandler(PostResponseModel::class.java,
                object : ResponseHandler<PostResponseModel>() {
                    override fun onSuccess(response: Response<PostResponseModel>) {
                        super.onSuccess(response)
                        //handle response
                        log.text = response.body.toString()
                    }

                    override fun onBeforeSend() {
                        super.onBeforeSend()
                    }

                    override fun onError(response: Response<PostResponseModel>?) {
                        super.onError(response)
                    }

                    override fun onFailed(e: Throwable?) {
                        super.onFailed(e)
                    }

                    override fun onComplete() {
                        super.onComplete()
                    }
                })
            //DO NOT FORGET TO CALL .run()
            .run(this)
    }
```

## GET  
Sample `GET` request:  
```kotlin
retrofitClient.Get<GetResponseModel>()
            .setPath("api/users/2")
            //set url params Key-Value or HashMap
            .setUrlParams("KEY","Value")
            .setResponseHandler(GetResponseModel::class.java,
                object : ResponseHandler<GetResponseModel>() {
                    override fun onSuccess(response: Response<GetResponseModel>) {
                        super.onSuccess(response)
                        log.text = response.body.toString()
                    }
                }).run(this)
```

## PUT  
Sample `PUT` request:  
```kotlin
retrofitClient.Put<PutRequestModel, PutResponseModel>()
            .setPath("api/users/2")
            //set headers Key-Value or HashMap
//            .setRequestHeader()
            //set url params Key-Value or HashMap
//            .setUrlParams()
            .setBody(PutRequestModel("morpheus","zion resident"))
            .setResponseHandler(PutResponseModel::class.java,object : ResponseHandler<PutResponseModel>(){
                override fun onSuccess(response: Response<PutResponseModel>) {
                    super.onSuccess(response)
                    log.text = response.body.toString()
                }
            })
            .run()
```

## PATCH  
Sample `PATCH` request:  
```kotlin
 retrofitClient.Patch<PatchRequestModel, PatchResponseModel>()
            .setPath("api/users/2")
            //set headers Key-Value or HashMap
//            .setRequestHeader()
            //set url params Key-Value or HashMap
//            .setUrlParams()
            .setBody(PatchRequestModel("morpheus","zion resident"))
            .setResponseHandler(PatchResponseModel::class.java,
                object : ResponseHandler<PatchResponseModel>() {
                    override fun onSuccess(response: Response<PatchResponseModel>) {
                        super.onSuccess(response)
                        log.text = response.body.toString()

                    }
                }).run()
```

## DELETE  
Sample `DELETE` request:  
```kotlin
 retrofitClient.Delete<DeleteResponseModel>()
            .setPath("api/users/2")
            //set headers Key-Value or HashMap
//            .setRequestHeader()
            //set url params Key-Value or HashMap
//            .setUrlParams()
            .setResponseHandler(DeleteResponseModel::class.java,
                object : ResponseHandler<DeleteResponseModel>() {
                    override fun onSuccess(response: Response<DeleteResponseModel>) {
                        super.onSuccess(response)
                        log.text = "Deleted Successfully"

                    }
                }).run()
```

## MULTIPART  
Sample `MULTIPART` request:  
```kotlin
   //Create a file object using file path
        val file = File(filePath)
        // Create a request body with file and image media type
        val fileReqBody = RequestBody.create(MediaType.parse("image/*"), file)
        // Create MultipartBody.Part using file request-body,file name and part name
        val part = MultipartBody.Part.createFormData("upload", file.name, fileReqBody)

        retrofitClient.MultiPart<MultiPartResponseModel>()
            .setPath("")
            .setPart(part)
            .setUrlParams("type","image")
            .setRequestHandler(MultiPartResponseModel::class.java,object :ResponseHandler<MultiPartResponseModel>(){
                override fun onSuccess(response: Response<MultiPartResponseModel>) {
                    super.onSuccess(response)
                    //success
                }
            }).run()
```