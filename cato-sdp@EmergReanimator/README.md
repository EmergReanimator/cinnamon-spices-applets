# Cato SDP

## Summary

**Cato-SDP@EmergReanimator** is a simple Cinnamon applet that shows the
connection status of the [Cato SDP](https://www.catonetworks.com/) (Software
Defined Perimeter) Linux client in the panel, and lets you connect or
disconnect it from a popup menu.

It drives the official `cato-sdp` command-line client shipped with Cato's
Linux Client package:

  * `cato-sdp start` &mdash; Connect
  * `cato-sdp stop` &mdash; Disconnect (also used to abort a stuck "Connecting")
  * `cato-sdp status` &mdash; Poll the current connection status

The panel icon changes color according to the current state (Disconnected:
grey, Connecting: green center with a white outline, Connected: green shield with a check mark).
A tunnel that came up without completing authentication (client state
`STATE_CONNECTED_UNAUTH`) is shown the same as Disconnected, with "Not
authenticated" in the tooltip/status; clicking **Connect** from this state
automatically stops the stuck tunnel first, then starts a new one. Cato's
"Direct Access" behavior &mdash; reported as "connected" while actually on the
office LAN with no SDP tunnel at all &mdash; gets its own icon (a network
symbol inside the shield) so it isn't mistaken for a real SDP tunnel. While
connecting, **Disconnect** stays enabled so a stuck or slow connect attempt
(`STATE_CONNECTING`) can be aborted with `cato-sdp stop` at any time &mdash;
whether the attempt was started from this menu or from the CLI directly.
Hovering over the icon shows a tooltip with the current state and, when
connected, connecting, not authenticated, or on direct access, the
connection/account name. An optional desktop notification is shown whenever
the status changes. The popup menu also has a **Statistics** submenu with
the client version, connection name, session duration, received/sent bytes,
and network
settings (interface, tunnel IP, internal IP, DNS).

When the client reports that a newer version is available, the popup menu
shows an **Update to version X** entry and a desktop notification is shown once
per new version. Clicking the entry runs `cato-sdp update`; because that command does
not reliably report failure, the applet checks the installed version before
and after (waiting up to a minute). If the version did not change, the
applet shows an error and asks for confirmation before falling back to
downloading the official Cato package (`.deb` or `.rpm`, from
`clientdownload.catonetworks.com`, using `curl`) and installing it with
administrator authorization (`pkexec`). Nothing is downloaded or installed
without your confirmation.

## Requirements

  * The Cato Linux Client must already be installed, and the `cato-sdp`
    executable must be available (either in your `PATH`, or its full path
    configured in the applet settings).
  * You must have already completed the initial SSO authentication for your
    account (run `cato-sdp start` once from a terminal if needed, especially
    for headless/no-browser logins with `--account`/`--user`).

## Settings

  * **Status check interval** &mdash; how often (ms) the applet polls
    `cato-sdp status`.
  * **Path to the cato-sdp executable** &mdash; only needed if `cato-sdp` is
    not in your `PATH`.
  * **Show desktop notifications** &mdash; notify when the connection status
    changes.
  * **Show a notification when a new client version is available** &mdash;
    one-time notification per new version.
  * **Debug mode** &mdash; logs every `cato-sdp` invocation (command, exit
    code, stdout/stderr) to Cinnamon's log, and reveals a **Copy Debug Info**
    entry in the popup menu to copy recent command history (and your
    effective `PATH`) to the clipboard for troubleshooting.

## Troubleshooting a failed connection

If "Connect" doesn't work:

  1. Enable **Debug mode** in the applet settings, then try connecting again.
  2. Open the Cinnamon log to see the exact command and its output:
     `journalctl --user -f /usr/bin/cinnamon`, or press `Alt+F2`, type `lg`,
     and check the *Errors & Warnings* tab (Looking Glass).
  3. Alternatively, click **Copy Debug Info** in the applet's popup menu and
     paste the result somewhere to inspect it.
  4. A common cause of failures is that `cato-sdp` isn't on the `PATH` that
     Cinnamon inherits (different from your terminal's `PATH`). If so, set
     the full path to the binary (e.g. `/opt/catonetworks/cato_client/cato-sdp`)
     in **Path to the cato-sdp executable**.

## Credits

Structure and async-subprocess conventions based on the
[VPN-Sentinel](https://cinnamon-spices.linuxmint.com/applets/view/VPN-Sentinel)
applet by claudiux.
