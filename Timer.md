# Overview
This script is a script that implements a simple timer.

# Usage
```
var timer = new KirinUtil.Timer(5);

function Update(e){
    if(!timer.Completed()){
        print("timer: " + timer.CurrentTime());
        if (timer.Update(e.getDeltaTime())) print("Time end1");
    }
}

var updateEvent = script.createEvent("UpdateEvent");
updateEvent.bind(Update);
```

# Methods
### Timer(float limitTime) : `void`
Set a timer.

### Timer.Update(float deltaTime) : `bool`
Update the timer. True will be returned when the time set in Timer (limitTime) is reached. Otherwise, false is returned.

### Timer.CurrentTime() : `float`
Returns the current time of the timer.

### Timer.Completed() : `float`
Returns whether the timer has completed.