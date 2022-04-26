# Directory Location
- `src/front-end`

# Requirements
- Google oauth2 credentials { CLIENT_ID + CLIENT_SECRET }
- .env file
- 

# Environment Variables
- Be sure to create a `.env` file in `src/front-end` (or wherever the Go code is placed)
```sh
touch .env
```
- `.env` must have 5 environment variables 
  - `GOOGLE_CLIENT_ID`, this is 
  - `GOOGLE_CLIENT_SECRET`
  - `SESSION_KEY`
  - `BENDPOINT`
  - `TYPE` 


# TLDR
```sh
cd src/front-end
cat <<EOF > .env
GOOGLE_CLIENT_ID=""
GOOGLE_CLIENT_SECRET=""
SESSION_KEY=""
BENDPOINT=""
TYPE=""
EOF
```