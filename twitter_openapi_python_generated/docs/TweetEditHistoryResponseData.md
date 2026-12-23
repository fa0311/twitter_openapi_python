# TweetEditHistoryResponseData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tweet_result_by_rest_id** | [**TweetEditHistoryResults**](TweetEditHistoryResults.md) |  | [optional] 

## Example

```python
from twitter_openapi_python_generated.models.tweet_edit_history_response_data import TweetEditHistoryResponseData

# TODO update the JSON string below
json = "{}"
# create an instance of TweetEditHistoryResponseData from a JSON string
tweet_edit_history_response_data_instance = TweetEditHistoryResponseData.from_json(json)
# print the JSON string representation of the object
print(TweetEditHistoryResponseData.to_json())

# convert the object into a dict
tweet_edit_history_response_data_dict = tweet_edit_history_response_data_instance.to_dict()
# create an instance of TweetEditHistoryResponseData from a dict
tweet_edit_history_response_data_from_dict = TweetEditHistoryResponseData.from_dict(tweet_edit_history_response_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


