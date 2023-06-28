```
store = {
  session: {
    user: { // or null if empty
      id,
      username,
      email,
      avatar,
      birthday
    }
  },
  servers: {
    allServers: { // for server discovery
      [serverId]: { // public servers only
        id,
        ownerId,
        name,
        about,
        image,
        numMembers
      }
    },
    allUserServers: { // server sidebar
      [serverId]: { // joined servers only
        id,
        ownerId,
        name,
        image,
      }
    },
    singleUserServer: { // current viewing
      [serverId]: {
        id,
        ownerId,
        name,
        about,
        image,
        private,
        channels: {
          [channelId]: {
            id,
            name,
            type,
          }
        },
        users: {
          [userid]: {
            id,
            username,
            avatar,
            role
          }
        }
      }
    },
  },
  channels: {
    singleChannel: {
      id,
      name,
      type,
      messages: {
        [messageId]: {
          id,
          channelId,
          userId,
          content,
          wasEdited,
          createdAt,
          updatedAt,
        }
      }
    }
  },
  communications: {
    allCommunications: {
      [commId]: {
        id,
        otherUser: {
          id,
          username,
          avatar,
        }
      }
    },
    singleCommunication: {
      id,
      otherUser: {
        id,
        username,
        avatar,
      },
      messages: {
        [messageId]: {
          id,
          commId,
          senderId,
          content,
          wasEdited,
          createdAt,
          updatedAt,
        }
      }
    }
  }
}
```