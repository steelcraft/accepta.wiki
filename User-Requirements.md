This document contains the description of **accepta** from the end users point of view.

###System Stakeholders

The system is intended for using by embedded engineers that want to automatize their acceptance tests.

###Preparing **accepta** to Work

In order to use **accepta** for acceptance testing the user should:

* connect the IB to the stand computer;
* connect the IB board to the SUT;
* write acceptance test scripts according to the system requirements for SUT.

###Executing of Acceptance Tests

There's two ways of executing acceptance tests with **accepta**:

* manual testing;
* automatic testing by means of CI system.

###Evaluation of Testing Results

On the end of the test scripts execution **accepta** should generate a detail report of all the detected errors.