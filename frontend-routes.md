Our components are organized like so:
 * `Root`
   * `App`
     * `ServerBar`
     * (mainComponents - containing posts)
     * `Footer`

The following routes, defined in `App`, will render compnents between `ServerBar` and `Footer`.
 * `/`
   * `LoggedInSplashPage`
   * `LoggedOutSplashPage`
 * `/login`
   * `SessionForm` 
 * `/signup`
   * `SessionForm`
 * `/servers/:serverId`
   * `ServerComponent`
   * `ChannelIndex`
     * `ChannelIndexItem`
 * `/channel/:channelId`
   * `PostIndex`
      * `PostIndexItem`
   * `PostForm`
 * `/users/userId`
   * `ProfileComponent`
 


