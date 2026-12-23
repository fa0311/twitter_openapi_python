# TweetEditHistoryResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**TweetEditHistoryResponseData**](TweetEditHistoryResponseData.md) |  | 
**errors** | [**List[ErrorResponse]**](ErrorResponse.md) |  | [optional] 

## Example

```python
from twitter_openapi_python_generated.models.tweet_edit_history_response import TweetEditHistoryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of TweetEditHistoryResponse from a JSON string
tweet_edit_history_response_instance = TweetEditHistoryResponse.from_json(json)
# print the JSON string representation of the object
print(TweetEditHistoryResponse.to_json())

# convert the object into a dict
tweet_edit_history_response_dict = tweet_edit_history_response_instance.to_dict()
# create an instance of TweetEditHistoryResponse from a dict
tweet_edit_history_response_from_dict = TweetEditHistoryResponse.from_dict(tweet_edit_history_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


