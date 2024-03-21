# Architectual Drivers:
## Design purpose:
> The purpose is to create an exploratory prototype of a brownfield system based in a mature domain.

## Quality attributes:
> * Low Latency: All checks shall be identified and presented to the user within 1 second of the error occurring.
> * High Learnability: The system shall be able to be learned in less than 1 hour.
> * Visible Feedback: Each check shall be clear and visible such that the user can identify the error within 1 second of it occurring. 
> * Stable and Flexible Logic: The system shall be flexible such that any new feature can be implemented in less than 8 hours. 

## Primary functionality:
> * Cursory Style Checks
> * Principle Style Checks
> * Pattern Style Checks
> * Automated UML production

## Concerns:
> * Refactoring established code base
> * Allocation of functionality to systems
> * Organization of the code base
> * Meeting internal functionality requirements
> * Integrating webserver functionality

## Constraints:
> * Project Timeline
> * Feature feasibility 

# Reference Architecture:
 Rich Client Reference Architecture:
> * Presentation Layer: Command Line, Java graphics, and Web User Interfaces; handles user inputs, outputs lint analysis
> * Domain Layer: Handles all linter checks. Designed in different modules based on different types of checks 
> * Data Source Layer: Handles any possible data loading/saving required by the operations in the domain layer
