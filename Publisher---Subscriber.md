In addition to wrapping rest api, row provides publisher/subscriber mechanism. This mechanism allows clients to subscribe to a topic (known as **event**s in row) and get messages that are published to it.

There are two ways to subscribe a client to an event:

1. **Call service method**: Using `SubscriberService`'s `subscribe(String event, PublishStrategy strategy, String userId, String sessionId)` you can subscribe user to an event. This method, returns `Subscription` and you can add the subscription details to response headers yourself, but that doesn't seem something you would want to do if you are subscribing a user other than the one currently sending the request.

2. **Use annotations**: By using annotations like `@PreSubscribe` and `@PostSubscribe` on your controller method, You can subscribe current user to an event. This is done through a default filter and subscription details are added to response headers.

The difference between `@PreSubscribe` and `@PostSubscribe` is that one subscribes user before controller method is invoked and the other one subscribes user after the method is invoked.

## PublishStrategy

PublishStrategy determines how we want to distribute the message to event subscribers. For example, ROW already provides two strategies:

1. SINGLE_SESSION: Sends published message to only one session of each subscriber.
2. USER_SESSIONS: Sends published message to all sessions of each subscriber.

