# Peer review for Freelance legal service

## Installation

Installation and running of the application is quite straight-forward. It is not difficult to achieve if the readme file is followed properly.

The duration of time from a fresh Ubuntu installation to the application running was 32 minutes and 20 seconds (excluding OS installation and updates).
This was measured in a VM environment - a native Linux system might be faster.

To make the installation even smoother, it could be possible to assemble a complete list of required terminal commands, which wouldn't require navigation to third party installation guides.

## Code review

The code appears to be of good quality. It can be seen that reasonable modular design has been followed.

Comments is the code are rather sparse, but it really does not affect the readability too badly. Most of the code is structured understandably anyway.

There are 16 runnable automated tests in the system and they seems to cover adequate portions of the use cases.

## Acceptance test

The use cases claimed to be functional by the team do indeed seem to work properly.

We experienced a crash when trying to change an user's email to a custom one and the applying to be a lawyer and accepting the request as an admin. 
However, this problem is also properly documented in the release notes by the team.

There were quite annoying issues, however, regarding the testability of the system. 
As the application does not have any test data in the system when testing locally, it is up to the tester to connect to the database manually to fill it with data.
Example of the troubles with a long chain of why's: cannot make a basic problem submission, because there are no problem types in the database, because an admin has not added any, 
because there is no admin user in the system initially.

We would suggest to add in test data for testing localy - it should be possible to create different configurations for added the data for test scenarios and leaving the data empty on production server.

## Summary

Overall, we suggest high marks for the team. 
Although we were quite unhappy for having to insert things into the database ourselves manually for testing purposes, 
we assumed this does not directly affect any of the 3 criteria given to assess the work.