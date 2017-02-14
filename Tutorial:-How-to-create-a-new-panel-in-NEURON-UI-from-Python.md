To create a new panel, simply import the `neuron_utils` library that ships with GeppetoJupyter and make use of neuron_utils utility functions to create panel elements (various input fields as needed), the panel itself and add the panel elements to the panel. 

Examples of this in action can be seen on [run_control.py](https://github.com/MetaCell/NEURON-UI/blob/development/libs/run_control.py), [cell_builder.py](https://github.com/MetaCell/NEURON-UI/blob/development/libs/cell_builder.py) and [point_process.py](https://github.com/MetaCell/NEURON-UI/blob/development/libs/point_process.py).

Panel elements can be buttons, checkbox, labels, text and dropdown fields and even other panels, and can be configured to execute NEURON commands in response to user actions. 

A basic example of how to create a simple button with `neuron_util` and associate an action to the click event is shown below:

`stopButton = neuron_utils.add_button('Stop')`

`stopButton.on_click(['h.stoprun = 1'])`

Alternatively the event handler can be passed via init parameters in the following fashion:

`singleStepButton = neuron_utils.add_button('Single Step', execute_neuron_command, extraData={'commands': ['h.steprun()']})`

In the code above `execute_neuron_command` is a custom defined callback handler in charge of running commands upon user events (default user event for buttons is of course the click event), see [run_control.py](https://github.com/MetaCell/NEURON-UI/blob/development/libs/run_control.py) for an implementation example.

A panel can then be initialized with panel items in the following way:

`runControlPanel = neuron_utils.add_panel('Run Control', items=[self.stopButton, self.singleStepButton, ...], widget_id='runControlPanel', position_x=700, position_y=150)`

`self.runControlPanel.display()`

Remember to specify as well what should be done when the panel is closed by creating a close method and link it with the panel:
`self.runControlPanel.on_close(self.close)`

`def close(self, component, args):`
        `# Close Jupyter object`
        `self.runControlPanel.close()`
        `del self.runControlPanel`

        `# Destroy this class`
        `RunControl.delete()`


Please refer to [run_control.py](https://github.com/MetaCell/NEURON-UI/blob/development/libs/run_control.py), [cell_builder.py](https://github.com/MetaCell/NEURON-UI/blob/development/libs/cell_builder.py) and [point_process.py](https://github.com/MetaCell/NEURON-UI/blob/development/libs/point_process.py) for self-contained meaningful examples.