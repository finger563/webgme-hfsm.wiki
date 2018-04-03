This page is intended as a simple process documentation - for in depth discussions about how to write code for the HFSM and how to add the generated HFSM code to your own project please see [How to Write HFSM Code](https://github.com/finger563/webgme-hfsm/wiki/How-to-write-HFSM-Code)

1. Make HFSM as normal, using the HFSM Visualizer
2. Mark set `isComplete` to `false` for any states that do not have functional code

   States that have `isComplete` set to `false` will have a dotted borders and will highlight in *red* empty `Actions` including actions on their `Internal Transitions`.

3. Disable any transitions to states that are not ready to be executed by setting the `Enabled` attribute on the transition to `false`.
  
   Transitions that have `Enabled` set to `false` will have _dotted_ lines instead of solid lines and will be excluded from the simulator and the generated code.

4. Iterate on the design and code within sub-states and begin enabling transition pathways and marking states complete as needed.

Following this, the code generators will not generate execution traces along transitions whose `Enabled` attribute is false.  Similarly, the _Simulator_ will not simulate event traces along these disabled transitions.

NOTE: States that have `isComplete` set to `false` will still be generated into code and can still be simulated, allowing you to iteratively develop until you decide the state is complete.