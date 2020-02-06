Our components are organized as follows:
 * Root
     * App
       * NavBar
       * Sidebar 
       * Main
       * Footer

The following routes, defined in App, will render components between NavBar and Footer.
 * /
   * Splash
 * /login
   * SessionForm
   * logout button if logged in
 * /signup
   * SessionForm
 * /channels/:id
   * Channel Show
   * Message Id that belongs to this channel
   * Create Message Form
 * /dm/:id
   * Direst Message Show 
   * Create Message Form
   * Message Id that belongs to this channel
 * /user/:id
   * User profile