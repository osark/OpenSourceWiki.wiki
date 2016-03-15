# Drupal 8 Training Challenges

## Introduction
In order to train our team for Drupal 8, we will design these challenges to be implemented by small teams of developers.

## Challenge Components

Each challenge should have the following components:

* *Focus*  
  This is the WHY behind the challenge. Focus represent the value delivered to other teams.
* *Phases*  
  Most important phases:
  * Planning
  * Development
  * Unit Testing
  * Retrospective
* *Output*  
  The repository representing production ready code that can be used in commerce projects.
* *Evaluation*  
  Feedback from the small team and other teams as well.

## Example Challenges

### Node Weight Sort (Drag-able Views)

**Focus**: Listing page for sorting nodes with weight fields.

**Phases**:

1. Planning:
   * Type of listing page? View, Controller?
   * Saving weights
2. Development
3. Unit Testing: End to end tests.
4. Retrospective

**Output**: New custom module `WeightSort`

### Mail Queue 

**Focus**: Queue emails to be patch sent on the request termination.

**Phases**:

1. Planning:
   * Services needed, and how to register email request.
   * Dependency modules
   * HTML and Plain text generation
2. Development
3. Unit Testing
4. Retrospective

**Output**: New custom module `MailQueue`

### Ad/Banner Random Selector

**Focus**: Choosing randomly which block should be displayed in specific regions.

**Phases**:

1. Planning:
   * Determining blocks to choose from.
   * Selecting regions and pages to display blocks into.
2. Development
3. Unit Testing
4. Retrospective

**Output**: New custom module `RandomBlockSelector`
