This guide assumes you have git, Java, and an IDE set up, and that you have already set up [Bridge Server](https://github.com/Sage-Bionetworks/BridgePF/wiki/bootstrap). This guide also assumes you know how to set up Bridge accounts and Synapse accounts and that you know how to use AWS.

# Configuration Files

In your home directory, you'll need to set up two files: **bridge-sdk.properties** and **BridgeExporter.conf**.

Your bridge-sdk.properties should have a single line

    env = local

This configures your local BridgeJavaSDK to use your local server instead of another stage. (If you're doing JavaSDK development or are running integ tests, you very likely have more than just this one line. That's fine.)

Your BridgeExporter.conf should look like

    bridge.env=local
    bridge.user=your-username-here

    bridge.worker.study=your-worker-account-here
    bridge.worker.email=your-worker-account-here
    bridge.worker.password=your-worker-account-here

    synapse.user=your-username-here
    synapse.api.key=your-api-key-here
    synapse.principal.id=your-principal-id-here

    local.exporter.ddb.prefix=your-ddb-prefix-here

* _bridge.env_ and _bridge.user_ should match the ones in your bridge-server.conf in your BridgePF env.
* _bridge.worker.study_, _bridge.worker.email_, and _bridge.worker.password_ should match the account credentials of the Bridge Worker account. By convention, this is in the api study. This account needs to have the WORKER role.
* _synapse.user_, _synapse.api.key_, and _synapse.principal.id_ should match the Synapse account you use to export data.
* _local.exporter.ddb.prefix_ is in the form "(env)-(user)-". For example, if env is "local" and user is "DwayneJeng", then the DDB prefix is "local-DwayneJeng-". Note the trailing dash. By convention, this should match your bridge.env and bridge.user parameters, but it's not required to.
* Optionally, you can override _local.attachment.bucket_ if your Bridge Server also overrides the attachment bucket.
* Optionally, you can override _local.exporter.request.sqs.queue.url_ to isolate your instance of the Bridge Exporter from any other developer's local instance.

# AWS Credentials

AWS credentials are handled transparently by the Default AWS Credentials Provider. See https://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/credentials.html for more details.

For local environments, the preferred way to set up credentials is either using environment variables AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY or by ~/.aws/credentials as described in the linked doc.

# Bootstrap DynamoDB Tables

You need to create two DynamoDB tables, (ddbPrefix)SynapseTables and (ddbPrefix)SynapseMetaTables. (For example, if your ddbPrefix is "local-DwayneJeng-", then the table names are "local-DwayneJeng-SynapseTables" and "local-DwayneJeng-SynapseMetaTables".

SynapseTables should have hash key schemaKey (string). SynapseMetaTables should have hash key tableName (string). Don't worry about rows or other columns. The exporter will automatically fill these in as it creates Synapse tables.