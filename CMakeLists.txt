# rmail - An obsolete Emacs mailer.
cmake_minimum_required(VERSION 3.16)

if(NOT DEFINED XEMACS_PKG_INSTALL_PREFIX)
  project(xemacs-pkg-rmail VERSION 1.16 LANGUAGES NONE)
  list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/../../cmake")
  find_package(XEmacs REQUIRED)
  include(XEmacsPackage)
  set(XEMACS_PKG_INSTALL_PREFIX "share/xemacs/xemacs-packages")
  set(XEMACS_PKG_SOURCE_DIR_rmail "${CMAKE_CURRENT_SOURCE_DIR}" CACHE INTERNAL "")
endif()

xemacs_add_package(
  NAME rmail
  VERSION 1.16
  PKG_TYPE regular
  CATEGORY standard
  REQUIRES tm apel mail-lib xemacs-base
  MAINTAINER "XEmacs Development Team <xemacs-beta@xemacs.org>"

  ELCS
    rmail-kill.elc rmail-xemacs.elc rmail.elc rmailedit.elc rmailkwd.elc
    rmailmsc.elc rmailsort.elc rmailsum.elc undigest.elc unrmail.elc

  STANDARD_DOCS

  DATA_FILES etc/BABYL
  DATA_DEST "."
)
