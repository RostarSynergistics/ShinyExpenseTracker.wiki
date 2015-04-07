Compared commits:

* start: [6b18e7f](https://github.com/RostarSynergistics/ShinyExpenseTracker/commit/6b18e7f7f410a172912d3e961c18201eba14a483)
* end: [faf4c53](https://github.com/RostarSynergistics/ShinyExpenseTracker/commit/faf4c53b68adce0055cca84af063b0e90eb47ad8)

[[Diffs|https://github.com/RostarSynergistics/ShinyExpenseTracker/compare/6b18e7f...faf4c53]]

Note: The report appears to have compared the commits backwards. It is very
unlikely that power usage decreased between these two commits.

The power usage between these two commits has increased significantly. This is most
likely due to the increase in the number of tests with the addition of the
`AddTagToExpenseClaimActivity`. This activity uses file operations any time 
the claim is saved (i.e., when the user returns from the activity), and, due
to the way the persister is set up, requires network connectivity to sync
with elastic search. Furthermore, anything that requires the controller object
often must go through many calls through many objects before a result is
returned.