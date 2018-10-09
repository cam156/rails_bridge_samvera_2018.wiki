# Course Overview
## House Keeping
  1. https://www.recurse.com/manual#sec-environment
  1. We only have 3 hours so take breaks as you need them, but we will take one break in the middle
## The course 
### Opening http://docs.railsbridge.org/testing-rails-applications/
### What Are Tests http://docs.railsbridge.org/testing-rails-applications/what_are_tests
### Frame works http://docs.railsbridge.org/testing-rails-applications/testing_frameworks
### Types of Tests http://docs.railsbridge.org/testing-rails-applications/types_of_tests
1. checkout master `git checkout master`
1. Follow instructions for Step 1 & Step 2 & Step 3 (your tests should pass)
1. checkout model_tests 
   ```
   git checkout -b my_model_tests
   git add .
   git commit -m "saving my model tests"
   git checkout model_tests
   ```
1. Go over model tests with the class
   1. Different Generator
       ```
        rails generate model Orange tree_id
       ```
   1. Added tests for assigning Trees to an Orange
   1. Added tests for assigning Oranges to a Tree
1. Follow instructions for Step 4 & Step 5
1. checkout controller_tests
   ```
   git checkout -b my_controller_tests
   git add .
   git commit -m "saving my controller tests"
   git checkout controller_tests
   ```
1. Go over controller tests with class
   1. Added check to make sure the oranges are populated
   1. Added show and new actions
1. Go over additional items added to set up for view tests
   1. Added name column to orange
      ```
      rails generate migration AddNameToOranges name
      ```
   1. Routes for entire resource
1. Follow Steps 7 & 8
1. checkout view_tests 
   ```
   git checkout -b my_view_tests
   git add .
   git commit -m "saving my view tests"
   git checkout view_tests
   ```
1. Go over view tests with class
   1. Added assigns
   1. Tested view content
1. checkout full_app
   1. used scaffold to create entire orange CRUD application
   1. Allows us to test an entire path in a feature test
1. write an integration test
1. Go over Integration Test with class
### Final Challange http://docs.railsbridge.org/testing-rails-applications/final_challenge
1. clone the repo
   ```
   cd ..
   git clone https://github.com/akanshmurthy/railsbridge-testfest.git
   cd railsbridge-testfest
   ```
1. run rspec and start fixing the tests

1. final solution
   ```
   https://github.com/cam156/railsbridge-testfest/commits/fixes
   ```
