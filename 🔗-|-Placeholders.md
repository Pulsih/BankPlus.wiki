> [!IMPORTANT]
> In order to use these placeholders you MUST download [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/), otherwise they won't be displayed.

> [!NOTE]
> `Support Formatting`: Means that the placeholder will return a number, and you can format it. 
>
> Available format identifiers:
>   - `formatted` -> Return formatted numbers like 12.32K.
>   - `formatted_long` -> Return formatted numbers like 12K.
>   - `long` -> Return formatted numbers like 12320.
>   - `no-identifier` -> Return formatted numbers like 12,320.
>
> Example: `%bankplus_balance_formatted%`, `%bankplus_capacity_long%`, `%bankplus_balance_formatted_long%`.

> [!NOTE]
> `Support Bank-Target`: Means that you can choose the target bank from where taking the informations, if not specified, the information will be taken from the main bank.
>
> Example: `%bankplus_balance{bank2}%` -> Return the balance of the "bank2" and not "main_bank".

Identifier | Support Formatting | Support Bank-Target| Description
------------- | ------------- | ------------- | -------------
%bankplus_balance% | yes | yes | Returns the bank balance of the player.
%bankplus_banktop_money_[position]% | no | no | Returns the money of the player in the selected position of the banktop. (config.yml to format)
%bankplus_banktop_name_[position]% | no | no | Returns the name of the player in the selected position of the banktop.
%bankplus_banktop_position% | no | no | Returns the position of the player in the banktop.
%bankplus_calculate_deposit_taxes_number_[amount]% | yes | yes | Returns the amount of money that would have been taken when making a transaction with the selected amount of money to deposit.
%bankplus_calculate_deposit_taxes_percentage_[amount]% | yes | yes | Returns the amount of money that would have been taken when making a transaction with the selected percentage of player bank balance.
%bankplus_calculate_withdraw_taxes_number_[amount]% | yes | yes | Returns the amount of money that would have been taken when making a transaction with the selected amount of money to withdraw.
%bankplus_calculate_withdraw_taxes_percentage_[amount]% | yes | yes | Returns the amount of money that would have been taken when making a transaction with the selected amount of taxes.
%bankplus_capacity% | yes | yes | Returns the capacity of the bank.
%bankplus_debt% | yes | no | Returns the debt of the player.
%bankplus_deposit_taxes% | no | no | Returns taxes rate for the deposit transactions.
%bankplus_interest_cooldown% | no | no | Returns how much time is left for the interest to be given.
%bankplus_interest_cooldown_millis% | no | no | Returns the cooldown but in milliseconds.
%bankplus_interest_rate% | no | yes | Returns the rate of the interest for that player.
%bankplus_level% | no | yes | Returns the current level of the bank.
%bankplus_next_interest% | yes | yes | Returns the expected amount of money from the next interest.
%bankplus_next_level% | no | yes | Returns the next level of the bank.
%bankplus_next_level_capacity% | yes | yes | Returns the next bank level capacity.
%bankplus_next_level_cost% | yes | yes | Returns the price to upgrade the bank.
%bankplus_next_level_interest_rate% | no | yes | Returns the next bank level interest rate.
%bankplus_next_level_offline_interest_rate% | no | yes | Returns the next bank level offline interest rate.
%bankplus_next_level_required_items[position]% | no | yes | Returns the next bank level required item names. `[position]` is optional, if you specify it, it will return the item in that position.
%bankplus_next_offline_interest_rate% | no | yes | Returns the next level rate of the offline interest for that player.
%bankplus_offline_interest_rate% | no | yes | Returns the rate of the offline interest for that player.
%bankplus_withdraw_taxes% | no | no | Returns taxes rate for the withdraw transactions.