# Members and invitations

Members are the people who can access the workspace. They're not CRM person records.

A member's role is `owner`, `admin` or `member`. A workspace can have several owners.

`change reverse` can't undo member or invitation changes.

## List members and invitations

```text
member list {"limit":100}
invitation list {"limit":100}
```

`member list` returns active members, and `invitation list` returns pending invitations. Set `email` in `invitation list` to see only the pending invitations for one address. The match ignores case and surrounding spaces.

Both lists return the oldest entries first, by join date or invitation creation date. Use a member's `id` (their user ID) for a `member` field or the `author` filter of `change list`. Use `expires_at` and `invitation_link` to check or share a pending invitation.

## Invite someone

First read the pending invitations for the email you plan to invite:

```text
invitation list {"email":"colleague@example.com"}
```

An empty invitation list does not rule out an existing membership. Invite only if `total` is 0, using that read's `read_id`:

```text
member invite {"email":"colleague@example.com","reason":"Give the new sales colleague workspace access","read_id":"<read_id>"}
```

The invitation grants the `member` role on acceptance. Check `delivery.sent`. If email delivery failed, report that the invitation exists and give the user `delivery.link`. Do not invite again.

An invitation can be accepted for 48 hours. The invited person has to sign in with the invited email address and accept it in the browser. Once it expires, you can invite the person again.

Report delivery without waiting for acceptance unless the task requires it.

## Change a member's role

For a role change or removal, use the `id` and `read_id` from the `member list` page that contains the member:

```text
member update {"id":"9Xq4tLm2Rv7Kp1Nz8Bw3Hc6Jd0Fy5Gsa","role":"owner","reason":"Share workspace ownership with the sales lead","read_id":"<read_id>"}
```

To transfer ownership, make another member an owner, then change your own role to `admin` or `member`.

## Remove a member

```text
member remove {"id":"9Xq4tLm2Rv7Kp1Nz8Bw3Hc6Jd0Fy5Gsa","reason":"Member left the company","read_id":"<read_id>"}
```

The member loses access right away.

## Revoke an invitation

Use an invitation ID and `read_id` from an `invitation list` page that contains the invitation:

```text
invitation revoke {"id":"c4d8e2f6g0h3","reason":"Invitation used the wrong email address","read_id":"<read_id>"}
```

Revoking cancels a pending invitation. If the person has already joined, remove the member instead.
