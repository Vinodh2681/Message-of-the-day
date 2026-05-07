<div align="center">
    <a href="http://www.initmax.com"><img src="./.readme/logo/initMAX_banner.png" alt="initMAX Logo"></a>
    <h3>
        <span>
            Honesty, diligence and MAXimum knowledge of our products is our standard.
        </span>
    </h3>
    <h3>
        <a href="https://www.linkedin.com/company/initmax/">
            <img alt="Static Badge" src="./.readme/logo/linkedin.png" height="32">
        </a>&nbsp;&nbsp;&nbsp;
        <a href="https://www.youtube.com/@initmax1">
            <img alt="Static Badge" src="./.readme/logo/youtube.png" height="32">
        </a>&nbsp;&nbsp;&nbsp;
        <a href="https://www.facebook.com/initmax">
            <img alt="Static Badge" src="./.readme/logo/facebook.png" height="32">
        </a>&nbsp;&nbsp;&nbsp;
        <a href="https://www.instagram.com/initmax/">
            <img alt="Static Badge" src="./.readme/logo/instagram.png" height="32">
        </a>&nbsp;&nbsp;&nbsp;
        <a href="https://x.com/initmax">
            <img alt="Static Badge" src="./.readme/logo/x.png" height="32">
        </a>&nbsp;&nbsp;&nbsp;
        <a href="https://github.com/initmax">
            <img alt="Static Badge" src="./.readme/logo/github.png" height="32">
        </a>
    </h3>
</div>
<br>

---
---

<br>
<br>
<div align="center">
    <h1>
        Message of the Day
    </h1>
    <h4><i>
        Informs Zabbix users about important events. Provides a centralized location for sharing critical updates, maintenance notifications, or other relevant information. 
    </i></h4>
    <br>
    <img alt="Static Badge" src="https://img.shields.io/badge/Required%20Zabbix%20version-7.0-red">
    <img alt="Static Badge" src="https://img.shields.io/badge/Required%20php%20version-8.0-blue">
</div>
<br>

<div align="center">
    <img src="./.readme/screen/dashboard.png" width="1000">
</div>
<br>
<br>

## Description
This Zabbix module informs users and administrators about important events. It provides a centralized location for sharing critical updates, maintenance notifications, or other relevant information to all system users.

<!-- *********************************************************************************************************************************** -->
<br>

## Key features
Enhance communication with Zabbix users and administrators with customizable notifications. Adjust message appearance using color coding to effectively prioritize information. The three-tiered timing system ("Show since", "Active since", "Active till") offers precise control over message visibility and relevance.

The repeat function automates recurring notifications, ideal for scheduled maintenance or periodic updates. This feature streamlines communication processes and ensures consistent information delivery.

This tool enable administrators to deliver clear, timely, and professional communications, improving operational awareness for all users.
<!-- *********************************************************************************************************************************** -->
<br>

### Message bar
Displays important notifications at the top of all application pages, including the message content with 'Active since' and 'Active till' dates. While closable, it reappears on page reload, ensuring critical information is not missed. This persistent behavior prevents users from claiming unawareness of important events.

<div align="center">
    <img src="./.readme/screen/bar.png" width="1000">
</div>

<!-- *********************************************************************************************************************************** -->
<br>

### Administration screen
The administration interface, accessible to users with Super Admin rights, provides a dedicated platform for managing message events within the system. It offers a clear overview of all configured notifications.

Users can efficiently organize and locate messages using filters for name, state (Any, Active, Approaching, Expired), and status (All, Enabled, Disabled). This functionality allows for quick access to relevant messages, including the ability to view and manage disabled notifications directly from the status column.

<div align="center">
    <img src="./.readme/screen/administration_motd.png" width="1000">
</div>

<!-- *********************************************************************************************************************************** -->
<br>

### Repeat messages

The repeat option enables scheduling of regular, repeating messages. When activated, it offers flexible configuration:

Set the frequency of repetition, choosing from daily, weekly, monthly, or yearly intervals. Fine-tune by specifying the number of days, weeks, months, or years between occurrences.

Define the duration of the recurring message series. Choose to repeat indefinitely, set a specific end date, or limit to a certain number of occurrences.

<div align="center">
    <img src="./.readme/screen/repeate.png" width="500">
</div>

<!-- *********************************************************************************************************************************** -->
<br>

### HTML tags support

In an upcoming version, we plan to introduce support for HTML tags in messages. This feature will allow:

Insertion of HTML tags into messages for enhanced formatting.
Ability to include clickable links directly in the message bar.

This functionality will enable better text formatting and more interactive message content, improving the overall user experience. Stay tuned for this enhancement in a future release.

**Example:**
  - `Upgrade Zabbix environment to 7.0.0 (<a href="https://www.zabbix.com/rn/rn7.0.0">Zabbix Release Notes</a>)`
    > Upgrade Zabbix environment to 7.0.0 (<a href="https://www.zabbix.com/rn/rn7.0.0">Zabbix Release Notes</a>)

<!-- *********************************************************************************************************************************** -->
<br>

### Configuration popup

<div align="center">
    <img src="./.readme/screen/configuration_popup.png" width="500">
</div>

<div align="center">

| Required | Field               | Description                                                                                                               |
|:--------:|---------------------|---------------------------------------------------------------------------------------------------------------------------|
| ❗        | **Name**            | The name of the event.                                                                                                    |
|          | **Show since**      | Used to inform users in advance that an event will occur. Specifies the date and time from which the message is displayed to users. Additionally, it is possible to define the color of the message bar until the event becomes active.  |
| ❗        | **Active since**    | Specifies the point in time from which the event is active. During this period, it is possible to define the color of the message bar to indicate the event's status. |
| ❗        | **Active till**     | The point in time when the event is deactivated.                                                                           |
|          | **Repeat**          | This option allows you to set recurrence for displaying regular messages.                                                  |
| ❗        | **Message**         | The message for users that will be displayed in the message bar.                                                           |
| ❗        | **Allow HTML tags** | Enable HTML tag translation in the message bar.                                                                            |

</div>

<br><br>
<div align="center">
    <a href="https://www.initmax.com/wiki/message-of-the-day/">
        <img alt="wiki" src="./.readme/logo/wiki.png" height="32"><br>
        <b>Documentation</b><br>
        <img alt="arrow" src="./.readme/logo/arrow.png" height="32">
    </a>
</div>
<br>
<br>

---
---

<br>
<div align="center">
    <a href="https://www.initmax.com/">
        <img alt="web" src="./.readme/logo/web.png" height="32"> initMAX.com
    </a>&nbsp;&nbsp;&nbsp;
    <a href="tel:+420800244442">
        <img alt="phone" src="./.readme/logo/phone.png" height="32"> +420800244442
    </a>&nbsp;&nbsp;&nbsp;
    <a href="mailto:info@initmax.com">
        <img alt="mail" src="./.readme/logo/mail.png" height="32"> info@initmax.com
    </a>
    <br><br><br>
    <a href="https://www.linkedin.com/company/initmax/">
        <img alt="linkedin" src="./.readme/logo/linkedin.png" height="32">
    </a>&nbsp;
    <a href="https://www.youtube.com/@initmax1">
        <img alt="youtube" src="./.readme/logo/youtube.png" height="32">
    </a>&nbsp;
    <a href="https://www.facebook.com/initmax">
        <img alt="facebook" src="./.readme/logo/facebook.png" height="32">
    </a>&nbsp;
    <a href="https://www.instagram.com/initmax/">
        <img alt="instagram" src="./.readme/logo/instagram.png" height="32">
    </a>&nbsp;
    <a href="https://x.com/initmax">
        <img alt="x" src="./.readme/logo/x.png" height="32">
    </a>&nbsp;
    <a href="https://github.com/initmax">
        <img alt="github" src="./.readme/logo/github.png" height="32">
    </a><br><br><br>
    <a><img src="./.readme/logo/zabbix-premium-partner.png" alt="Zabbix premium partner" width="80"></a>&nbsp;&nbsp;&nbsp;
    <a><img src="./.readme/logo/zabbix-certified-trainer.png" alt="Zabbix certified trainer" width="80"></a>
    <br><br><br>
    <a>
        <img src="./.readme/logo/agplv3.png" alt="agplv3" width="100">
    </a>
</div>