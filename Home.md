Welcome to the wikiWebHook wiki!
How we Plan to manage bounces email, complaint and unsubscribe request.

Some of the reasons why email might bounce are: Incorrect / fake email address, blocked emails etc., For bounces and complaints we are going to use the AWS SNS in combination with the listed below strategies and more to address this issue:

1. we will set up a double opt-in sign-up process that requires our users / subscribers to confirm their subscription twice. This will definitely prevents adding invalid or non-existent emails to our list since subscribers need to verify the subscription by clicking on a link within our welcome email.

2. We shall Segment our mailing list based on demographics, interests, preferences, and others. Doing so will allow us to personalize our content, making emails we sent out as relevant and engaging to users/ subscribers as possible.

3. We have process in place to scrutinize our mailing list to identify contacts / subscribers who are no longer interested in receiving our mails / messages and purge such email address from our mailing list. This we believe will lowers potential spam complaints because of messages we send to contacts who are not interested in engaging with our emails.

Testing Webhook

```mermaid
   stateDiagram
   direction LR
   [*] --> Waiting
   Waiting --> Processing
   Processing --> Successful
   state Processing {
     direction LR
     Incomplete --> Complete
   }
   Processing --> Failed
```
