# Bus Management System in C

A console program, written in C/C++ for a data structures course project, that lets students of a university look up bus schedules, keep a ride balance and book rides. An administrator can look up member records.

This is an academic project from 2016. It is not maintained.

## Features

- Register and log in as a student (name, PRN and password). Each member's data is saved in a text file named after the member.
- Show your balance and recharge it.
- View the schedule and catalog of current buses: SIT to city, city to SIT, and the on-campus shuttle ("symbus", hill base to hill top and back).
- Book a ride. The program checks that your balance is enough.
- Show your booking history.
- Admin login: look up a member's name, PRN, balance and booking history.

## Requirements

The program uses `conio.h` and `system("cls")`, so it builds and runs on Windows only. Use a compiler that provides `conio.h`, such as MinGW (g++) or Turbo C++/Dev-C++.

## Build and run

Put `membership.cpp`, `account.h` and `DSA_project.h` in one folder, then compile `membership.cpp`:

```
g++ membership.cpp -o membership.exe
```

Run `membership.exe` from the same folder, because member data files are created in the working directory.

No prebuilt binary is included: build from source as above.

## Project structure

| File | Purpose |
| --- | --- |
| `membership.cpp` | Main menu, registration, login, admin menu |
| `account.h` | Balance, recharge, booking and booking history |
| `DSA_project.h` | Bus schedules and catalog |
| `admin.txt` | Placeholder admin account file (username, password, registration number), one value per line |

## Status and known limits

- Account files, including `admin.txt`, store passwords in plain text. The tracked `admin.txt` holds placeholder values only.
- Signing in with the username `admin` opens the admin menu without checking the password.
- This is a classroom demo from undergraduate study and is not suitable for real use.
- Letting an administrator re-enter bus details and schedules was planned but is not finished.

## License

MIT. See [LICENSE](LICENSE).
