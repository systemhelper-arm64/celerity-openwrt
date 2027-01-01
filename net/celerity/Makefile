# OpenWrt 25.12 package for celerity (apk).
#
# The source tree is normally pre-populated in dl/celerity-$(PKG_VERSION).tar.gz
# by CI from the main repository tag. PKG_SOURCE_URL is the fallback for a
# manual build from a public checkout; PKG_HASH=skip allows either source
# (the main repository is private, so its tarballs are not hash-pinned here).
include $(TOPDIR)/rules.mk

PKG_NAME:=celerity
PKG_VERSION:=0.24.1
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/systemhelper-arm64/celerity/tar.gz/v$(PKG_VERSION)?
PKG_HASH:=skip

PKG_LICENSE:=MIT
PKG_MAINTAINER:=systemhelper-arm64
PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/meson.mk

MESON_ARGS += \
	-Dembed_config=false \
	-Dquic=false

# 32-bit MIPS has no inline 64-bit atomics; the binary uses _Atomic uint64_t
# (log.c, config.c, conn.c, tls13_psk.c), so link libatomic there.
ifneq ($(findstring mips,$(CONFIG_ARCH)),)
  EXTRA_LDFLAGS += -latomic
endif

define Package/celerity
  SECTION:=net
  CATEGORY:=Network
  TITLE:=VLESS + REALITY + Vision proxy daemon
  URL:=https://github.com/systemhelper-arm64/celerity
  DEPENDS:=+libopenssl +libpcre2 +ca-bundle +kmod-tun +(mips||mipsel):libatomic
endef

define Package/celerity/description
  Celerity is a single-binary VLESS + REALITY + Vision proxy daemon with
  SOCKS5/HTTP/direct/TUN inbounds, rule-based routing and a control plane.
endef

define Package/celerity/conffiles
/etc/config/celerity
/etc/celerity/celerity.conf
endef

# meson.build derives CR_VERSION from `git describe` and falls back to the
# hardcoded project() version when the source tarball has no .git (git
# archive). That literal lags release tags, so align it with PKG_VERSION
# before configuring; fail hard if meson.build no longer has the line.
define Build/Prepare
	$(call Build/Prepare/Default)
	grep -q "^  version: '[^']*'," $(PKG_BUILD_DIR)/meson.build
	sed -i -e "s/^  version: '[^']*',/  version: '$(PKG_VERSION)',/" $(PKG_BUILD_DIR)/meson.build
	grep -q "^  version: '$(PKG_VERSION)'," $(PKG_BUILD_DIR)/meson.build
endef

# Build only the daemon binary (the package does not ship the test binaries
# or the native build-machine tools), and skip meson.mk's `ninja install`
# (meson.build has no install targets); stage the binary explicitly instead.
define Build/Compile
	+$(NINJA) -C $(MESON_BUILD_DIR) celerity
endef

define Build/Install
	$(INSTALL_DIR) $(PKG_INSTALL_DIR)/usr/bin
	$(INSTALL_BIN) $(MESON_BUILD_DIR)/celerity $(PKG_INSTALL_DIR)/usr/bin/celerity
endef

define Package/celerity/install
	$(INSTALL_DIR) $(1)/usr/bin $(1)/etc/init.d $(1)/etc/celerity
	$(INSTALL_DIR) $(1)/etc/config $(1)/lib/upgrade/keep.d
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/bin/celerity $(1)/usr/bin/celerity
	$(INSTALL_BIN) ./files/celerity.init $(1)/etc/init.d/celerity
	$(INSTALL_CONF) ./files/celerity.config $(1)/etc/config/celerity
	$(INSTALL_CONF) $(PKG_BUILD_DIR)/celerity.conf.example $(1)/etc/celerity/celerity.conf
	$(INSTALL_DATA) ./files/celerity.keep $(1)/lib/upgrade/keep.d/celerity
endef

$(eval $(call BuildPackage,celerity))
