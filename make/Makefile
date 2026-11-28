PKG_NAME    := myapp
VERSION     := 1.0.0
ARCH        := all
BUILD_DIR   := build/$(PKG_NAME)
DEB_FILE    := build/$(PKG_NAME)_$(VERSION)_$(ARCH).deb

.PHONY: all deb clean

all: deb

# Build the .deb package
deb: $(DEB_FILE)

$(DEB_FILE): src/myapp.sh packaging/control
	@mkdir -p $(BUILD_DIR)/DEBIAN
	@mkdir -p $(BUILD_DIR)/usr/local/bin
	# Copy metadata and binaries into the staging directory
	install -m 0644 packaging/control $(BUILD_DIR)/DEBIAN/control
	install -m 0755 src/myapp.sh $(BUILD_DIR)/usr/local/bin/$(PKG_NAME)
	# Set root ownership on files inside the archive and build
	dpkg-deb --build --root-owner-group $(BUILD_DIR) $(DEB_FILE)

clean:
	rm -rf build
