When collecting audio recordings from users, it is important to give them a prompt to read.

The following scripts help turn regular text into tokens which can be inserted into the database and used in the Eyra app.

[Make_Tokens_From_Text](https://github.com/Eyra-is/Eyra/blob/master/Backend/scripts/make_tokens_from_text.py)
[tokens_to_sql.py](https://github.com/Eyra-is/Eyra/blob/master/Backend/scripts/tokens_to_sql.py)

Do something similar to [add_extra_2016-04-28.sh](https://github.com/Eyra-is/Eyra/blob/master/Backend/scripts/add_extra_2016-04-28.sh) in order to add the tokens to the database.

Now the tokens should be in the database and fetched into the Eyra app.
