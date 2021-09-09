_subject to change as development continues_

[State Info](https://github.com/zanehamadi/Party-Lure/wiki/State-Info)

```javascript
{
    users: {
       session: {
          id: 1
          username: "Demo"
          email: "demo@aa.io"
          role: "role"
          job: "job"
          level: 20
          url: 'url.aws.com'
       }
       profile: {
           id: 1
           username: "name"
           email:"email@email.com"
           role: "role"
           job: "job"
           level: 20
           url: 'url.aws.com'
       }
    }
    roles:{
        roleId: {'rolestuff'}
    }
    jobs:{
        jobId:{'jobstuff'}
    }
    activity:{
        activityId:{'activitystuff'}
    }
    posts: {
        user:{'users posts'}
        profile:{'profile posts'}
        home:{'active posts'}
    }
    comments:{
        postComments:{'all of a posts comments'}
        user:{'all of a users comments'}
    }
    party:{
        userParties:{'all of session users parties'}
        postParty:{'the party attached to party'}
        profileParties:{' all of the parties of the profile you are viewing'}
    }
}
```