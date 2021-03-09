Example of using R devtools package to install the branch with the current test version.

    devtools::install_github(
      repo = "robpayn/solartools",
      ref = "test_v0.1",
      subdir = "pkg",
      force = TRUE,
      build = TRUE
    )

