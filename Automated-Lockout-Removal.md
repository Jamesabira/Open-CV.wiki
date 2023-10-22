

# Automated Lockout Removal

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## Overview

The Automated Lockout Removal is a Node.js script that automates the process of unlocking user accounts that have been temporarily locked due to too many failed login attempts. This script helps maintain the security of user accounts while ensuring that users are not permanently locked out due to temporary issues.

### Features

- Periodically checks the user database for accounts that meet the lockout removal criteria.
- Unlocks accounts that have met the specified criteria (e.g., account locked for more than 30 minutes with a limited number of recent failed login attempts).
- Allows for customization of criteria and scheduling intervals.
- Provides logging and error handling for robust performance.

## Getting Started

### Prerequisites

- Node.js: Make sure you have Node.js installed on your system.

### Installation

1. Clone this repository to your local machine:

   ```bash
   git clone https://github.com/abirajames/automated-lockout-removal.git
   cd automated-lockout-removal
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

### Configuration

- Modify the `config.js` file to adjust the lockout removal criteria, database connection settings, and scheduling intervals.

### Usage

To run the lockout removal script:

```bash
node unlockAccounts.js
```

This will start the automated lockout removal process based on your configured criteria and scheduling.

## Configuration

You can customize the behavior of the automated lockout removal by adjusting the settings in the `config.js` file. Here are some of the key configuration options:

- `lockoutCriteria`: Define the criteria for lockout removal.
- `schedulingInterval`: Set the time interval for running the script.
- `database`: Configure the database connection settings.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contributing

- If you want to contribute to this project, please fork the repository and submit a pull request.
- For major changes, please open an issue first to discuss what you would like to change.

## Acknowledgments

- [node-cron](https://github.com/node-cron/node-cron): A great library for scheduling tasks.
- [Mongoose](https://mongoosejs.com/): A MongoDB library for Node.js.

## Contact

- For questions, issues, or feedback, please contact abirajames:
(https://github.com/abirajames).

## Support

If you encounter any issues or need assistance, please [create an issue](https://github.com/yourusername/automated-lockout-removal/issues).

## Roadmap

- Future enhancements and features can be outlined in the roadmap section.

---

