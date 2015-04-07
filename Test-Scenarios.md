Test Scenarios:

- What happens when there are no updates
- What happens when there are updates
- What happens when the updates modules list is restricted
- What happens when a setting is set in ~/.drupdates/settings.yaml
- What happens when a setting is set via CLI
- What happens if you don't run build
- What happens if you don't run updates
- What happens if you don't run reports
- What happens if you submit a deployment ticket
- What happens if you don't submit a deployment ticket
- What happens when the db doesn't exist already
- What happens when a file is removed by an update
- What happens when a file is added by an update
- What happens when a sites sub-folder has a symlink
- What happens when a sites sub-folder has a read-only file
- What happens when a sites sub-folder has a read-only directory
- What happens if we run pre/post build/update commands
- What happens if the repo ships with only a make file
- What happens if the repo ships with both a make file and a full repo
- What do you do if the make fails (example a patch fails to apply)
- What happens if there webroot is built with make and shipped with git (ie allowing symlinks to be in webroot), ensure symlinks aren't deleted
- What happens if there are custom and contrib folders and Drupdates is told to ignore custom folder
- What happens if there are custom and contrib folders and Drupdates is told NOT to ignore custom folder
- What happens fir working dir isn't writable
- What happens if api_call fails because of receiving resource (ie site times out)
- What happens if the working dir has '~', or $HOME in the beginning
- What happens if there are multiple working directories
- What happens if the multiple working directories have different ways they build sites
- What happens when the mysql super user password = ""
Settings tests:
- test that default are being red
- test thet ~/.drupdates/settings.yaml is being read
- test that the plugin settings are read
- test that the options passed on CLI are read
- test that the prompts settings are read
- Test that the settings are not reading settings from other settings
- What happens if any of the following settings are set via the CLI
  workingDir, datastoreDriver, datastorePort, datastoreHost, webrootDir