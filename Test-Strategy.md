# 📑 General Information

* Testing for releases and hotfixes on a single test server
* The test server is linux based and runs Matlab 2019a (for now)
* Other operating systems (mac & windows) will still be supported, but immediate support after release/hotfix won't be guaranteed
* For each release/hotfix we will run:
  - `xASL_qc_TestExploreASL.m`
  - `xASL_test_FullPipelineTest.m`
  - `xASL_test_UnitTesting.m`