The Testrail API provides a lot of options for automating reporting. Below is an example approach that can be leveraged in other projects, that has been designed based on the approaches used on the Blackboard project

# Overview
- **NOTE:** There are 2 main reasons for the workflow strategy used here:
  - Some Testrail requests have required data, such as ID numbers so the request knows where its going. For example, you need to know the Testrun ID so you can send a GET request to find the ID #s of the testcase instances and map them to their titles, so that any code can know where to send results.
  - Our work greatly benefits from organizing our test results, this is especially true when automating result reporting due to the sheer quantity of reporting that is possible. 
    - Testrail provides an almost endless variety of ways to organize result reporting. There are many other strategies that could be used here!

## Strategy

### Test ID and Testruns: The Bare Minimum
1. The bare minimum needed to send a Testrail report is the Test ID of the Testcase within a Testrun that you want the report sent to.
2. There are not many ways to get Test IDs from the API, the way we use here is sending a GET request for the details of a Testrun.
3. To do so we need a Testrun ID. We can input this manually to target an existing Testrun, or we can create a new Testrun and automatically capture the ID when we create it

### Milestones: Complicating Our Approach for Organizational Benefits
Using Milestones gives us Testrail locations to organize Testruns into. This can be helpful in automation, otherwise the list of Testruns can quickly get out of control.

## Example Workflow

### Testrun ID
1. If creating a new Testrun:
    2. Ask the user the Milestone questions
    3. Create the Testrun
4. If using an existing Testrun:
  5. Skip the Milestone sections. The Testrun will already know what Milestone it is in.
  6. Ask the user for the Testrun ID #

### Milestone ID
1. If using a new Milestone, create it
2. If using an existing Milestone, ask the user for its ID #
3. If not using a Milestone, move on

### Testcases and Test ID #
1. Prerequisite: Get Testun ID #
2. Get the list of Testcases in the Testrun and the corresponding ID #s for each

### Reporting Results to Testrail
1. Prerequisite: Get the mapping of test ID # to test title (stored in my testsList dictionary variable)
2. Send results to the test ID

### Other Considerations

- **Reporting individual results vs bulk reporting:**
  - This approach reports each Testcase as soon as its result is ready. However, Testrail supports sending bulk results, and doing so would be much faster. The downside of bulk reporting though, is if anything interrupts your run, you won’t get any results. This is a strategy decision to be made on a project basis.
- **Test Suites:**
  - This approach uses Test Suites. If a Testrail Project doesn’t use Suites, then the approach would need to be adjusted.
  - This approach uses all Testcases in the specified Test Suite. However the API does support specifying Testcases during Testrun creation, if desired. Leveraging this functionality can be complicated, but it does have potential use.
