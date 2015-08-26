
Abstract First Stage Started

Have script responding to /bal /help and /pay

cant get file operations to work after trying different stuff all day
going to focus on the array that handles the contents of the file since that will just work the same
once file loading works anyway, except load the contents instead of get it from a debug string.


                Development target progress
                Achieved\n
                    1: Create a placeholder script that loads off workshop, assign contributors
                Pending
                    2: Configure script to read a config file containing things like starting balance, server bank balance, currency name, server trading company name, delivery method, delivery speed etc - although they will be placeholders at this stage they should read into memory
                    3: Configure script to log players into a file with a starting balance-[nothing works so far, its either f'kin not allowed, or doesnt work]
                    4: Add a command to permit players to examine their balance\n -[Command added but not functional]
                Future\n
                    5: Add a command for admins to set players balances
                    6: Add a command to allow players to transfer their balance to other players
                    7: Add a database of all ores and resources (and blocks?) and assign an arbitrary default value for each ore
                    8: Add a command to read the price of a particular resource from this data base
                    9: Configure script to create a file with the "server pool" balance of each resource type.
                    10: Configure some sort of file to record items particular players have for sale, what quantity, and what price - universal auction market?
