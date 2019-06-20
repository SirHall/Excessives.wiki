# Global Events

## Description

This is a modified version of [Fuzzy Hobo's event class](https://github.com/FuzzyHobo/UnityCallbackAndEventTutorial/blob/master/Assets/Scenes/EventCallbackScene/Event.cs). 

Now even safer and faster and without garbage!

When projects get really large there is a need to split up the project into smaller manageable chunks. One great way to do this is to decouple for example an audio system from all of it's callers. 

In a normal scenario, any time any system wanted to play a sound they'd make a direct call to the audio engine. What if you want to be able to simply rip out all audio engine code, whilst leaving everything else intact(including the calls to the audio engine) and still have the project run without issue?

What if you need to send a message to a particular object, but don't want to deal with holding object references?

This is where the GlobalEvents class comes in. Since it is assumed that this class will be used heavily throughout a project, ensuring performance and a garbage is kept to a zero is a priority.

## Declaration

To create a new global event (DebugEvent in this case): 

```csharp
public class DebugEvent : GlobalEvent<DebugEvent>, IDisposable {
	public int VerbosityLevel;
}
```

## Calling

To call DebugEvent:

```csharp
using (var e = DebugEvent.Get()) { //Grab ownership of event instance
	e.VerbosityLevel = 3;
	e.Description = "Something happened!";
} //Event get's fired on dispose
```

## Usage

Calling this event never creates a new instance of the event, but instead gets ownership of a pooled instance of the event.

To allow for manual cleanup after an event is fired, you can override the `void Reset()` method which is called after an event is fired, and on initialization. 

```csharp 
public class StatementEvent : GlobalEvent<StatementEvent>, IDisposable {
	public int num = 0;

	protected override void Reset() {
		num = 0;
	}
}



//The method that is called on the listener when the event is fired.
void EventFired(StatementEvent e) { }

//Run this when a listener is created
StatementEvent.RegisterListener(EventFired);

//Run this when a listener is destroyed
StatementEvent.UnregisterListener(EventFired);



//Calling the event 1,000,000 times
for (int i = 0; i < 1000000; i++) {
	//We don't need to be a subscribed listener of the event to call it
	using (var e = StatementEvent.Get()) { //Grab ownership of event instance
		e.num = i;
	} //Event get's fired on dispose
}