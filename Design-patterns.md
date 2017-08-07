# Design patterns  
Currently two design patterns are being used:  
### State  

I am using State design to switch between several independent scenes. By scenes I mean set of GUI objects rendered together. For example MainState represents scene that is used to select radio station, play it, change the volume etc. For now all states are initialized at the start of the program and when we need to change to another state we just need to change the visibility of the both states. For example:  
When going from MainState to SettingsState the StatesManager just hides all widgets that were visible, and makes visible all widgets belonging to SettingsState.  
Code sample:
```C++
void StatesManager::switch_state(States::ID id)
{
	if (states_.find(id) == states_.end())
		throw std::exception("State not registred.");
	for (auto& state : states_)
	{
		if (state.first == id)
			state.second->change_visibility(true);
		else
			state.second->change_visibility(false);
	}
}
```


### Observer
There are many reads about Observer pattern (for example [here](https://www.codeproject.com/Articles/328365/Understanding-and-Implementing-Observer-Pattern)) so I will not talk much about it. Basically Observer instances are waiting for something specific to happen and when it does, they fire corresponding code. In our case one observer is a StreamObserver that waits for things such as change in volume, new station event etc.