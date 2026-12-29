# Location

Location APIs expose device position subject to platform permissions and privacy controls. Request only the level of access needed, at the moment it is useful, and explain the user benefit before asking.

Distinguish foreground from background location, approximate from precise access, and one-time reads from subscriptions. Stop location watchers when no longer needed, handle permission changes and unavailable services, and avoid collecting or retaining location without a clear product reason.

**Exercise:** Display a one-time current location with permission-denied and timeout recovery paths. Consult the current platform and library documentation for permission configuration.