To create a new panel, simply import the `neuron_utils` library that ships with GeppetoJupiter and make use of neuron_utils utility functions to create panel elements, the panel itself and add thepanel elements to the panel. 

Examples of this in action can be seen on [run_control.py](https://github.com/MetaCell/NEURON-UI/blob/development/libs/run_control.py), [cell_builder.py](https://github.com/MetaCell/NEURON-UI/blob/development/libs/cell_builder.py) and [point_process.py](https://github.com/MetaCell/NEURON-UI/blob/development/libs/point_process.py).

Panel elements can be buttons, input and text fields, and can be configured to execute NEURON commands in response to user actions. 

An example of creating a simple button with neuron_util and associating an action to the click event is provided below:

`stopButton = neuron_utils.add_button('Stop')`

`stopButton.on_click(['h.stoprun = 1'])`

Alternatively the event handler can be passed via init parameters:

`singleStepButton = neuron_utils.add_button('Single Step', execute_neuron_command, extraData={'commands': ['h.steprun()']})`

Where execute_neuron_command is a custom defined callback handler in charge of running commands upon click event (default user event for buttons).

A panel can then be initialized with panel items in the following way:

`runControlPanel = neuron_utils.add_panel('Run Control', items=[self.stopButton, self.singleStepButton, ...], widget_id='runControlPanel', position_x=700, position_y=150)`

`self.runControlPanel.display()`

Please refer to [run_control.py](https://github.com/MetaCell/NEURON-UI/blob/development/libs/run_control.py), [cell_builder.py](https://github.com/MetaCell/NEURON-UI/blob/development/libs/cell_builder.py) and [point_process.py](https://github.com/MetaCell/NEURON-UI/blob/development/libs/point_process.py) for self-contained meaningful examples.