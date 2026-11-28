PREFIX  = /usr/local
BINDIR  = $(PREFIX)/bin
LIBDIR  = $(PREFIX)/lib
DESTDIR =


.PHONY clean

# Portable macros using shell variables
INSTALL_BIN = mkdir -p "$(DESTDIR)$(BINDIR)" && \
              find "$$_src" -type f -perm -111 -exec install -m 0755 {} "$(DESTDIR)$(BINDIR)"/ \;

INSTALL_LIB = mkdir -p "$(DESTDIR)$(LIBDIR)" && \
              find "$$_src" -type f \( -name "*.so*" -o -name "*.a" \) -exec install -m 0644 {} "$(DESTDIR)$(LIBDIR)"/ \;

###

# not first (the default), and not a prerequisite. That means it'll never run unless you explicitly call make clean
