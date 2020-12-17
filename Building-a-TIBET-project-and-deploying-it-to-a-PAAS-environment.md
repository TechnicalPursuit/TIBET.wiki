Building and deploying a TIBET project into a PAAS environment involves setting up some configuration parameters and then issuing a series of commands on the command line.

The `tibet deploy` command currently supports 2 PAAS environments: AWS Elastic Beanstalk and Azure Webapps.

First, configure the `tds.json` file with the required parameters for the particular PAAS environment being targeted. These entries should go under the `deploy` section which should be placed directly under the desired environment (or the `default` environment settings if they apply to all environments).

Here is a set of settings for AWS Elastic Beanstalk:

```
 "deploy": {
            "awselasticbeanstalk": {
                "account": "",
                "profile": "development",
                "region": "us-east-1",
                "appname": "TIBETAWSEBSTest",
                "solutionstack": "64bit Amazon Linux 2018.03 v2.16.2 running Docker 19.03.13-ce"
            }
        }
```

And here is a set of settings for Azure Webapps:

```
 "deploy": {
            "azurewebapps": {
                "username": "bedney@technicalpursuit.com",
                "resourcegroupname": "TIBETAzureTestResourceGroup",
                "resourcegrouplocation": "Central US",
                "containerregistryname": "TIBETAzureTestContainerRegistry",
                "containerregistrysku": "Basic",
                "appserviceplanname": "TIBETAzureTestPlan",
                "appservicesku": "B1",
                "appname": "TIBETAzureTest"
            }
        }
```

More information about these parameters can be found in the documentation for the respective PAAS services.

Next, after these settings have been added to the `tds.json`, perform following steps *inside* of the project directory:

1. Build the project with the `--release` flag. This is a convenience flag for turning `--minify`, `--gzip` and `--brotli` on.

```
tibet build --release
```

2. Update the application's version. Here we're 'auto bumping' the patch number with the `--patch` flag, but the same can be done to the major and minor version numbers with the `--major` and `--minor` flags respectively:

```
tibet version --patch --suffix final
```

3. Commit those changes to the project's git repository:

```
git commit -am "Update app to latest version"
```

4. Run the `tibet deploy` command with the proper subcommand matching the PAAS service that the app will be deployed to (currently, either `awselasticbeanstalk` or `azurewebapps`:

```
tibet deploy awselasticbeanstalk
```

Those commands will output the URL on the PAAS service where the new TIBET application can be found.