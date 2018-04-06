# Customizing the tool

## Override thresholds

The used thesholds can be overwritten in the .NET user.config file.

```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
    <userSettings>
        <Insight.Properties.Settings>

... Example ...     
	    <setting name="MinCouplingForChangeCoupling" serializeAs="String">
                <value>10</value>
            </setting>
... Example ...

        </Insight.Properties.Settings>
    </userSettings>
</configuration>
```
Following thresholds are supported for hotspot visualization

* MinLinesOfCodeForHotspot <br/>
  Default is 1.
* MinCommitsForHotspots <br/>
  Default is 3.

* MaxWorkItemsPerCommitForSummary 200

Following thresholds are supported for change coupling 
* MinDegreeForChangeCoupling <br/>
  Minimum degree for change coupling in percent. Default is 40. <br/>
  This means that the probability that file A changes when file B is changed is 0.4.
* MinCouplingForChangeCoupling <br/>
  Minmum number of couplings. Default is 20.
* MaxItemsInChangesetForChangeCoupling <br/>
  Maximum items in a change set. Default is 300. Allows to ignore larger merge commits.


## Show change coupling for logical components instead of files
In order to show change couplings for logical components instead of files put a mapping file with the exact name **logical_components.xml** into your Cache directory.

The file looks like this:

```
<Mappings>
    <Mapping key="\Insight\" value="Application" />
    <Mapping key="Insight.Analyzers" value="Analyzers" />
    <Mapping key="Insight.GitProvider" value="Git" />
    <Mapping key="Insight.SvnProvider" value="Svn" />
    <Mapping key="Insight.Metrics" value="Metrics" />
    <Mapping key="Insight.Shared" value="Shared" />
</Mappings>
```

