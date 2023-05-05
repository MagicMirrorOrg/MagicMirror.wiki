Module.register("MMM-ARIA", {
  // Default module config.
  defaults: {
    language: "en",
  },

  start: function() {
    this.sendSocketNotification("INIT", this.config);
  },

  socketNotificationReceived: function(notification, payload) {
    if (notification === "RESPONSE") {
      this.playResponse(payload);
    }
  },

  playResponse: function(response) {
    var audio = new Audio("data:audio/wav;base64," + response);
    audio.play();
  }
});