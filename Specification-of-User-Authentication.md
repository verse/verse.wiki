# User Authentication #

It is assumed that user authentication runs over secured transport layer protocol, which has already authenticated the verse server machine, established an encrypted communication channel, and computed a unique session identifier for this session.

Verse client can start user authentication in PARTOPEN mode, when verse server listen at secured datagram (UDP) socket. When verse server listen at TCP secured socket, then verse client begins data exchange with user authentication. When user authentication is finished, then verse client can negotiate new port number of new datagram connection.

The verse client begins user authentication with *USER_AUTH_REQUEST* system command. This command has following structure:

      0                   1         1         2     2
      0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 ...
     +---------------+---------------+---------------+-------------.....-------------+---------------+-----
     |   OpCode=7    |     Length    | String_Length |           User_Name           |  Auth_Method  |  ...
     +---------------+---------------+---------------+-------------.....-------------+---------------+-----

* *ID=7*: ID of *USER_AUTH_REQUEST* _(length of item: 8bits)_
* *Length*: of this command in bytes _(length of item: 8bits)_
* *String_Length*: length of user name _(length of item: 8bits)_
* *User_Name*: user name without terminating '\0' character _(length of item: variable, influenced by previous item)_
* *Auth_Method*: method of authentication. _(length of item: 8bits)_

Supported methods of authentication:

* *RESERVED = 0* (Should never be used)
* *NONE = 1* (Not Recommended)
* *PASSWORD = 2* (Required)
* *HOSTBASED = 3* (Optional)

Server should ignore *NONE* type of user authentication. This type of user authentication is used by client to get list of supported user authentication from the server. The client usually begin user authentication with following message:

      0                   1         1         2     2
      0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 ...
     +---------------+---------------+---------------+-------------.....-------------+---------------+
     |   OpCode=7    |     Length    | String_Length |           User_Name           |      NONE     |
     +---------------+---------------+---------------+-------------.....-------------+---------------+

When client wants to use unsupported authentication method, then server has to reply with message *USER_AUTH_FAILURE*, that has following structure:

      0                   1         1         2     2
      0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 ...
     +---------------+---------------+---------------+---------------+---------------+
     |   OpCode=8    |     Length    | Auth_Method_1 |     ...       | Auth_Method_N |
     +---------------+---------------+---------------+---------------+---------------+

When server didn't find user_name in database or provided password is wrong, then server reply with following message:

      0                   1         1
      0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5
     +---------------+---------------+
     |   OpCode=8    |   Length=2    |
     +---------------+---------------+

When user authentication is successful, then server reply with *USER_AUTH_SUCCESS* system message:

      0                   1                   2                   3                           6
      0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8     7 8 9 0 1 2 3
     +---------------+---------------+---------------+---------------+-------------.....-------------+
     |   OpCode=9    |   Length=10   |            User_ID            |           Avatar_ID           |
     +---------------+---------------+---------------+---------------+-------------.....-------------+

* *User_ID* is unique ID of authenticated user _(length of item: 16bits)_
* *Avatar_ID* is unique ID of avatar (unique ID of this verse client session) _(length of item: 32bits)_

This section is WIP and it is inspired by SSH authentication described in [RFC 4252](http://www.ietf.org/rfc/rfc4252.txt).

## User Authentication Using Password ##

When clients want to use password authentication and server support this method of user authentication, then client sends following system command:

      0                   1         1         2     2
      0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 ...
     +---------------+---------------+---------------+-------------.....-------------+---------------+---------------+-------------.....-------------+
     |   OpCode=7    |     Length    | String_Length |           User_Name           |    PASSWORD   | String_Length |            Password           |
     +---------------+---------------+---------------+-------------.....-------------+---------------+---------------+-------------.....-------------+

## Examples of User Authentication ##

This is example of communication between the verse client and verse server, when client wants to authenticate user with username: _joe_ and password: _QX9#amD1_. The verse server supports only password authentication in this case and user authentication is successful:

          [client]:A                                         [server]:B
              o                                                  o
              |                                                  |
              |                                                  |
              | USER_AUTH_REQUEST user_name=joe auth_method=NONE |
              +------------------------------------------------->+----+
              |                                                  |    |
              |  USER_AUTH_FAILURE count=1 auth_method=PASSWORD  |    |
         +----+<-------------------------------------------------+<---+
         |    |                                                  |
         |    |        USER_AUTH_REQUEST user_name=joe           |
         +--->+------auth_method=PASSWORD password=QX9#amD1----->+----+
              |                                                  |    |
              |     USER_AUTH_SUCCESS user_id=3 avatar_id=10     |    | 
              +<-------------------------------------------------+<---+
              |                                                  |
              .                                                  .
              .                                                  .

Following example demonstrates flushing of unknown user. The authentication request from unknown user should not be flushed immediately, but it should be flushed in second phase. Potential attacker could not guess valid usernames but only combinations of usernames and passwords:

          [client]:A                                         [server]:B
              o                                                  o
              |                                                  |
              |                                                  |
              | USER_AUTH_REQUEST user_name=sue auth_method=NONE |
              +------------------------------------------------->+----+
              |                                                  |    |
              |  USER_AUTH_FAILURE count=1 auth_method=PASSWORD  |    |
         +----+<-------------------------------------------------+<---+
         |    |                                                  |
         |    |          USER_AUTH_REQUEST user_name=sue         |
         +--->+------auth_method=PASSWORD password=password----->+----+
              |                                                  |    |
              |             USER_AUTH_FAILURE count=0            |    | 
              +<-------------------------------------------------+<---+
              |                                                  |
              .                                                  .
              .                                                  .