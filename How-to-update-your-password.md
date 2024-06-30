1. On your server, run `docker exec -it CONTAINER_ID /bin/sh` to enter dawarich app container sh
1. Run `bin/rails` console to enter Rails console
1. Execute `user = User.find_by(email: "YOUR_EMAIL")` replacing email with your own
1. Execute `user.update!(password: "NEW_PASSWORD", password_confirmation: "NEW_PASSWORD")`
1. Done!