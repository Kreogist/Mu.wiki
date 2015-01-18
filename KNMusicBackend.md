KNMusicBackend provides the music playing ports for KNMusicDetailTooltipBase and KNMusicHeaderPlayerBase.

### Public Functions
* bool available();

Returns if the backend can be load successfully. 

* void loadMusic(const QString &filePath);
* qint64 duration() const;
* qint64 position() const;
* void playFile(const QString &fileName);
* void playSection(const QString &fileName, const qint64 &start=-1, const qint64 &duration=-1);
* void play();
* void pause();
* void stop();
* void resetMainPlayer();
* int volume() const;
* void loadPreview(const QString &filePath);
* qint64 previewDuration() const;
* void playPreviewFile(const QString &fileName);
* void setPreviewSection(const qint64 &start=-1, const qint64 &duration=-1);
* void playPreviewSection(const QString &fileName, const qint64 &start=-1, const qint64 &duration=-1);
* void playPreview();
* void pausePreview();
* void stopPreview();
* void resetPreviewPlayer();
* void loadUrl(const QString &url);
* int volumeMinimal();
* int volumeMaximum();