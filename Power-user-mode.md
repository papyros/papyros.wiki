This is inspired by [Sam Hewitt's discussion on Google+](https://plus.google.com/116597364982833470829/posts/AiMipv62yLg)

It would be nice to have some sort of "power user mode" where by default things like the terminal, advanced system settings, a tweak tool, disk management, etc. should be hidden from the user.

### User Stories

 * As a user, I want to not be able to break my system unintentially, so I can use my computer to do cool things and not have to fix my mistakes
 * As a power user, I want to be able to get under the hood and break stuff, so I can make my computer do whatever I want
 * As a simple user, I want to be limited from doing almost anything, so I can use my computer safely for my skill level
 * As a kiosk owner, I want to only allow users to do one thing, so they can't break my kiosk or do bad things

### Ways to implement a power user mode

 * Hide applications from the system menu
 * Disable features in system applications
 * Show apps and features in power user mode
   * Optionally prompt for a password/passcode 