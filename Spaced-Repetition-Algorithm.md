1. To create a habit, there should be a scheduled time of the day when review reminders should be sent. That will create a sustainable habit; particular time of the day sets the environment and the context. This time should be settable in the settings.
There should be an option to review twice a day regularly. Morning & evening. Serious students would definitely prefer this.

2. But this need not suffice. We can create a much better recall if reminders are repeated multiple times a day. There could be a configuration in the settings to turn this off; maybe we can A/B whether to give this setting. Also, this should be marked red if it is turned off along with informing user that this downgrades the core ability of the app.
Besides multiple reminders per day should not be too many. For e.g., 10 reviews a day is too many and might sour many users' willingness to continue using the app.
What could be the cap on this number? 3-4 seems fine: MAX_REVIEWS_PER_DAY. This should also be configurable.

3. Does it make sense to put 1) & 2) in separate notification channels.

4. Using 1) & 2) we can say that 2) should keep a healthy distance from the scheduled reminders 1) since reviews will anyway be done at scheduled time; it seems intuitive to keep that one heavy and others light.

5. There should be a limit on new cards being introduced: newer facts are harder to memorize. This could be set as 5: MAX_NEW_CARDS.

6. Reviewing incorrect guesses is preferable to new facts.

7. We can make it a policy to introduce new cards only in the daily scheduled time instead of other non-scheduled reminders. This keeps it familiar. So that would imply, only previously shown cards should be shown in non-scheduled reminders. This makes it feel like a catchup rather than an intense session.

8. There should be a cap on total number of cards to review in a session: MAX_CARDS_PER_SESSION ~ 50; if we assume 3-5 seconds per card, it amounts to about 4 minutes which is manageable.

9. There should be a cap on total number of cards shown which were forgotten (in the last session) : MAX_FORGOTTEN_CARDS ~ 5. It's hard memorizing 2-3 facts; something like 10 would be too many.

10. MAX_CARDS_PER_SESSION - (MAX_FORGOTTEN_CARDS + MAX_NEW_CARDS): cards that the user remembered.

11. To start with for simplicity, we can just keep scheduled reminders. In that case, only logic needed is card selection. Once that works, work can be done on other parts of the app to keep momentum; post that we can get back to non-scheduled reminders.

12. To make the habit easy to form, starting few days should be easy and light.