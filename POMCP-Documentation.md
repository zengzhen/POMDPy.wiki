Documentation for interface in this POMCP implementation

### Main Modules
* Solver (POMCP)
* Model (env)
* Agent

### Agent - agent.py
This is the main interface running POMCP in an environment represented by model.py: `Agent(model, solver)`

* `model.draw_env()`: print environment graphically in terminal
* `model constructor`: model.py assigns all arguments (e.g. max_particle_count)
* `model.create_action_pool()`: calls following
```
DiscreteActionPool -> model.get_all_actions(): returns a list of all actions in datatype DiscreteAction 
```
* `model.create_observation_pool(self)`: constructs `DiscreteObservationPool`
* `model.reset_for_epoch()`: Defines behavior for resetting the simulator before each epoch
* `model.create_root_historical_data()`: reset smart data for the root of the belief tree, if smart data is being used, dataype `HistoricalData`
* `model.sample_an_init_state()`: Samples an initial state from the initial belief, datatype `DiscreteState`
* `model.reset_for_simulation()`: The Simulator (Model) should be reset before each simulation
* `model.generate_step(state, action)`: Generates a full StepResult, including the next state, an observation, and the reward
* `model.update(step_result)`: Update the state of the simulator with sim_data, nothing much
* `model.generate_particles()`: **NOTE** need to define similarity function if continuous observation data. It is direct comparison between 
* `model.get_max_undiscounted_return()`: Calculate and return the highest possible undiscounted return
* `model.get_legal_actions(state)`: Given the current state of the system, return all legal actions
* `model.generate_particles_uninformed()`
* `model.create_root_historical_data(self.agent)`
* `model.is_terminal(state)`: Returns true iff the given state is terminal

