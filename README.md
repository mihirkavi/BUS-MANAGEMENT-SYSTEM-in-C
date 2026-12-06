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

The repository also contains a prebuilt `membership.exe` and precompiled header files (`*.gch`). I did not verify the prebuilt binary. Building from source is the safer route.

## Project structure

| File | Purpose |
| --- | --- |
| `membership.cpp` | Main menu, registration, login, admin menu |
| `account.h` | Balance, recharge, booking and booking history |
| `DSA_project.h` | Bus schedules and catalog |
| `admin.txt` | Admin account data read at login |

## Status and known limits

- The admin credentials are stored in plain text in `admin.txt`, and passwords are stored unencrypted. This is a classroom demo and not suitable for real use.
- Letting an administrator re-enter bus details and schedules was planned but is not finished.

## License

MIT. See [LICENSE](LICENSE).
