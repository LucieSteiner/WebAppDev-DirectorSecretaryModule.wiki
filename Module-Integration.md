The complete project contains the following modules:

1. User management and authentication
2. Trial balance (fast record entry, part of accountant's module)
3. Profit and loss report
4. Administrator dashboard
5. Chart of account
6. Account and Company management
7. Auditor and delegate's module
8. Accountant and delegate's module
9. Accountant delegate task list
10. Director and company secretary's module

As all the modules have been developped separately, there should still be a step a integration, for the project to meet the requirements. This would include adjustements in the database schema, as there would only be one database, and also in the routes. This module currently does not take authentication into account, as it has been developed in another module. Knowing how the information about the current user is stored would be necessary in this module. Integration of the different modules would also imply to use filters, in order to apply authorizations given to the different roles.