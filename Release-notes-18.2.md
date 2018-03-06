#### New Dashboard -- Performance Improvements UX Enhancements
Quicker Dashboard #4081 #4254 #3920


#### Elastic Agent Status report 
https://github.com/gocd/gocd/pull/4164
https://github.com/gocd/gocd/commit/516998364e1dd6e9c8868c207fb7a750ce2025ac


#### Improvements
* Introduce GO_MATERIAL_HAS_CHANGED environment variable to describe whether the material has changed for the current pipeline run.
https://github.com/gocd/gocd/pull/4220
https://github.com/gocd/gocd/commit/e65fbbaede43af88eaa26e7196f21af3a6119cad
Need to document this here: https://docs.gocd.org/18.2.0/faq/environment_variables.html

* Persist Agents search results across page navigations
https://github.com/gocd/gocd/pull/4393
https://github.com/gocd/gocd/commit/00989519bea226fca97febe15c992324ff00abcd

* Introduce go.spa.refresh.interval and go.spa.timeout System Properities
https://github.com/gocd/gocd/issues/4404
https://github.com/gocd/gocd/pull/4434
https://github.com/gocd/gocd/commit/36a6294d48dad5b18b7173a0148592f2c7d15a06


#### Bug Fixes
* Support Gitlab username for Gitlab material webhook notifications
https://github.com/gocd/gocd/pull/4211
https://github.com/gocd/gocd/commit/9c4829e87ec47fd835579d0dc2779233c7b00330

* Show Server Health Messages on SPAs
https://github.com/gocd/gocd/issues/4232
https://github.com/gocd/gocd/pull/4265
Add screenshot of agents page/plugin settings page

* Fixed infinite redirection on unsuccessful authentication using web based Authorization plugins
https://github.com/gocd/gocd/issues/3899
https://github.com/gocd/gocd/pull/4274

* Fixed console log character encoding issue
https://github.com/gocd/gocd/pull/4044
https://github.com/gocd/gocd/issues/3926
https://github.com/gocd/gocd/issues/3442
https://github.com/gocd/gocd/commit/dab2c7c92fc28db35cbc7600b4366197cff99ce1

* Show approval related errors on Pipeline config SPA

* Add an http:// prefix to tracking tool links that do not start with http:// or https://.
https://github.com/gocd/gocd/pull/4356
https://github.com/gocd/gocd/commit/157f12d46b0eedc35b7d4be147caf77590aeac41

* Persist Dashboard search results across page navigations
https://github.com/gocd/gocd/issues/3739
https://github.com/gocd/gocd/issues/4111
https://github.com/gocd/gocd/issues/4396
https://github.com/gocd/gocd/commit/77e7a5c2481e29875b96a18c18918a44d6c56a59


#### API Changes

* Introduction of Pipeline Pause/Unpause API v1
https://github.com/gocd/gocd/issues/4076 
https://github.com/gocd/gocd/pull/4188 
https://github.com/gocd/gocd/commit/612c66ac50c24c53fc2db7400386d14faafbd87b
https://api.gocd.org/18.2.0/#pause-a-pipeline
https://api.gocd.org/18.2.0/#unpause-a-pipeline


* Introduction of Pipeline Unlock API v1
https://github.com/gocd/gocd/issues/4237
https://github.com/gocd/gocd/pull/4243
https://github.com/gocd/gocd/commit/b52aff7071e0c91d3048b16bcadb63f703ae2495
https://api.gocd.org/18.2.0/#releasing-a-pipeline-lock


* Introduction of Pipeline schedule API v1
https://github.com/gocd/gocd/issues/4319
https://github.com/gocd/gocd/pull/4346
https://github.com/gocd/gocd/commit/666b20667e0e3df1834e7e8a339bd1d527db545b
https://api.gocd.org/18.2.0/#scheduling-pipelines


* Introduction of Server Health Messages API v1
https://github.com/gocd/gocd/issues/4231
https://github.com/gocd/gocd/pull/4256
https://github.com/gocd/gocd/commit/6dfa18fe9bc7cd315ec2db964980a0a0b00d9dd2
https://api.gocd.org/18.2.0/#server-health-messages


* Introduction of Template Authorization API v1
https://github.com/gocd/gocd/issues/3081
https://github.com/gocd/gocd/pull/3963
https://github.com/gocd/gocd/commit/0353bb6881e314bf08597967d6185bb66f7ddbab
Pending documentation


#### Deprecations

* Pipeline config API v3 and v4
* Pipeline schedule API
* Pipeline Pause/Unpause API
* Pipeline unlock api