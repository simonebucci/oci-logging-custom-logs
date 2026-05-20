# How to Create a Custom Log in OCI Logging Service

Custom logs in **Oracle Cloud Infrastructure Logging Service** provide a simple and effective way to collect log files from your compute instances and centralize them in one place for **searching, troubleshooting, and analysis**. Whether you want to monitor operating system activity or capture application-specific events, custom logs help bring that data into OCI Logging for easier visibility and management.

The setup process is straightforward and consists of **two main steps**. First, you create the **custom log object** in OCI Logging. Then, you create the **agent configuration** that tells the Oracle Cloud Agent exactly which log file should be collected and forwarded.

In this guide, we will walk through the complete process using an **Oracle Linux** instance and the /var/log/messages file as the sample log source.

## Before You Begin

Ensure the following prerequisites are in place before you start:

- An OCI compute instance is running a supported operating system
- Oracle Cloud Agent is installed and enabled on the instance
- You have the required permissions to create dynamic groups, policies, and logging resources

## Step 1: Verify the Custom Logs Monitoring Plugin

Before creating the custom log, verify that the logging agent is installed, enabled, and running on the instance. In the OCI Console, go to **Compute** and select **Instances**, then click the name of the instance to open the **Instance details** page. Open the **Management** tab, and under **Oracle Cloud Agent**, confirm that **Custom Logs Monitoring** shows as **Enabled** and **Running**. If it is not enabled or running, enable it before proceeding with the custom log configuration.

![Figure 1](assets/custom-log-oci-logging-service-01.png)

This plugin is what allows the instance to collect and forward custom log data to OCI Logging.

## Step 2: Create a Dynamic Group for the Instance

The agent configuration relies on a host group, which for OCI instances is typically implemented by using a dynamic group.

Create a dynamic group that includes the target instance or instances. In this example, the dynamic group is defined by the instance OCID. You can configure the group to include a single instance or multiple instances, depending on how many systems need to send the same custom log.

To create a dynamic group, go to **Identity & Security**, select **Identity**, then go to **Domains**, and choose your desired domain. Then navigate to **Dynamic Groups** and click **Create dynamic group** to create a new one with the matching rule below.

```text
ANY {instance.compartment.id = '<compartment ocid>'}
```

![Figure 2](assets/custom-log-oci-logging-service-02.png)

Once the dynamic group is created, you are ready to configure logging.

## Step 3: Create the Custom Log Object

To begin, navigate to **Observability & Management** and then click on **Logging**, go to **Logs** and click **Create Custom Log**.

Enter the required information for the new custom log:

- **Custom log name**
- **Compartment**
- **Log group**

If you do not already have a destination log group, you can create one first. To do that, under log group select create new. Give it a meaningful name and choose the correct compartment. This log group will act as the container for your custom log.

![Figure 3](assets/custom-log-oci-logging-service-03.png)

Once everything is filled in, click **Next**.

Now it is time to create the **agent configuration**, which is the component that tells the Oracle Cloud Agent exactly which log file to monitor and forward to OCI Logging.

Start by entering a **configuration name** and selecting the correct **compartment**. Under **Host Groups**, choose **Dynamic Group** as the group type, then select the dynamic group you created earlier. This ensures the configuration is applied to the target instance or group of instances.

![Figure 4](assets/custom-log-oci-logging-service-04.png)

Next, define the **configuration type** as **Logging**. In the **Agent Configuration** section, you can configure one or more **log inputs**, depending on how many files you want to collect.

![Figure 5](assets/custom-log-oci-logging-service-05.png)

For each log input:

- Set **Input Type** to **Log Path**
- In **Input Name**, enter a descriptive name for the log source
- In **File Paths**, specify the full path of the log file on the machine

This is where you tell OCI which file should be monitored and ingested.

You will also see **advanced parser options** during the configuration process. These options are helpful when the log file uses a structured format and you want OCI Logging to interpret the content in a more meaningful way instead of treating each entry as plain text. Depending on the format of your source log, you can choose parsers for formats such as **CSV**, **Syslog**, or **JSON**.

If the file you are collecting is a standard plain-text system log, such as a typical Linux log file, you can usually leave these parser settings unchanged and continue with the default configuration.

Before you complete the setup, take a moment to verify that the destination settings are correct. Confirm the selected **compartment**, **log group**, and **log name**. These settings determine where the ingested log data will be stored in OCI Logging. Also, make sure that the path from which you are collecting the logs has the correct read and write permissions for the Oracle Cloud Agent.

Once everything has been reviewed and confirmed, click **Create**.

At that point, the custom log and its agent configuration are created and linked together, allowing the Oracle Cloud Agent to begin collecting data from the specified file path and sending it to OCI Logging.

## Step 4: Confirm the Log Is Active

In the OCI Console, go to **Observability & Management**, open **Logging**, and then select **Log groups**.

Open the log group you selected when creating the custom log and click the **Logs** tab. You should now see the newly created custom log listed among the available logs.

Verify its status to confirm that the configuration was created successfully. The log should appear as **Active**.

Even when the status is active, log ingestion is not always immediate. It can take a few minutes before the first log entries are collected and become visible in **Search**, so do not worry if the search results are empty right away.

![Figure 6](assets/custom-log-oci-logging-service-06.png)

## Step 5: Search the Log

Once the custom log is **Active**, go to **Observability & Management**, open **Logging**, and then select **Search** to confirm that log data is being ingested successfully.

![Figure 7](assets/custom-log-oci-logging-service-07.png)

In the search interface, click **Select logs to search**. From there, choose the appropriate **compartment**, the correct **log group**, and then the **custom log** you created. When your selection is complete, click **Continue** to display the results.

![Figure 8](assets/custom-log-oci-logging-service-08.png)

It is best to keep the scope of the search as narrow as possible. Selecting the entire compartment can pull in unrelated service logs from other resources, which can make the results harder to read. For a cleaner and more relevant view, select only the log group and the specific custom log you want to validate.

After the search is applied, the custom log entries should start appearing in the results pane. If you do not see entries immediately, give it a few minutes and refresh the page, since log ingestion may take a short time after the log becomes active.

## Final Thoughts

You can extend the value of custom logs even further by creating a **Service Connector**, which allows you to route log data from OCI Logging into other OCI services for additional processing, analysis, or alerting.

For example, you can forward custom logs to services such as:

- **Monitoring**, to create metrics and alarms based on log events
- **Logging Analytics**, for deeper analysis, pattern detection, and troubleshooting
- **Other OCI integrations**, depending on your operational or reporting needs

This turns custom logs into more than a searchable data source. It makes them part of an automated observability workflow, where log data can drive insights, alerting, and downstream actions.

Using /var/log/messages on Oracle Linux is a common and practical starting point because it provides immediate visibility into system activity. However, the same approach can easily be applied to many other log sources, including application logs, JSON-formatted logs, syslog-based files, and other custom text logs generated by your environment.

Once the configuration is in place and logs begin flowing, **Search** becomes a powerful tool for validating ingestion, filtering relevant events, and investigating issues with full context. This makes custom logging not only useful for visibility, but also an important part of a broader observability and troubleshooting strategy in OCI.
