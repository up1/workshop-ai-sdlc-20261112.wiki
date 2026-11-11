# Workshop AI Native SDLC from [Skills](https://github.com/addyosmani/agent-skills)
* user's requirement
* create `intent.md`
* create `spec.md` from intent
* create `plan.md` from spec
```
Intent => Spec => Plan
```

## 1. Requirements Gathering
* Use `interview-me` or `grill-me` or `grilling` skill
* Output=`intent.md`

```
/interview-me use data from 

Web application on web only

Goals
* modern website
* User friendly

Feature lists
* login with username and password
``` 

## 2. Create spec from requirement
* Use `spec-driven-development` or `to-spec` skill

```
/to-spec read data from @workshop-portal.md
```

or use `prompt or command`
```
/spec create spec from file
```

## 3. Create plan/todo from spec
```
/planning from file @file:spec.md
```
