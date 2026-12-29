# Changelog

The program has no numbered versions yet: use the latest commit on `main`.

## Unreleased

- **Contacts:** a name, company or address with a semicolon (`;`) is no longer cut when it goes
  from one program to the other, and a line break inside a field can no longer become another field.
- **Security:** the check for an open Thunderbird calls Windows' own `tasklist.exe` by its full path.
- The code goes through Ruff and Bandit on every change, and the security contact is now
  `contato@gavicode.com`.

## 2026-11-27

- Messages deleted in Thunderbird are no longer exported, and one malformed message does not stop
  the folder.

## 2026-09-14

- First version: e-mail migration between Thunderbird and Outlook, both ways, plus address book.
