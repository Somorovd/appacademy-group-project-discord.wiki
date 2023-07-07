```
store = {

  session: {
    user: { ...userData }
  },

  servers: {
    allUserServers: {
      [serverId]: { ...serverData }
    },
    singleUserServer: {
      channels: {
        [channelId]: { ...channelData }
      },
      users: {
        [userid]: { ...userData }
      }
    },
    discoverableServers: {
      [serverId]: { ...serverData }
    }
  },

  channels: {
    singleChannel: {
      ...channelData,
      messages: [{ ...messageData }]
    }
  },

  communications: {
    allCommunications: {
      [commId]: { ...commData }
    },
    singleCommunication: {
      communication: { ...commData },
      messages: {
        [messageId]: { ...messageData }
      }
    }
  }

}

```