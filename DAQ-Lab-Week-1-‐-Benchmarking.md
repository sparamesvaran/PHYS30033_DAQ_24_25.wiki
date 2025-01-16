# `DAQ Lab Week 1 - Benchmarking`

* Can you evaluate the latency of the current DAQ system design?
    * i.e. how long does it take for a temperature sample to propagate from the ADC to the receiving DAQ computer?
        * focus on the latency of the processing performed by the Pico micro-controller
* Can you analyse the Pico code and draw a flow diagram describing the sequence of steps of the micro-controller code?
* Can you estimate how long each step takes?
    * What factors contribute to each step’s processing time?
    * Is the processing time always the same?