# How to use the user factory

- Open iex with `iex -S mix` to open iex in the project context
- use `Redezvous.UserFactory.build_user!()` to create a default user with `%{email: "test@test.com", password: "password",name: "test test"}` as params or you can pass a map with your preferred email, password and name to the user you want to create for testing