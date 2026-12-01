# DOCKER-VERSION 1.1.0

#inherit from the base container, which have all the needed script to launch tasks
ARG    VERSION=latest
ARG    REGISTRY=ghcr.io
FROM   ${REGISTRY}/inginious/env-r:${VERSION}
LABEL  org.inginious.grading.name="R-bio"

# Ncpus: install independent packages in parallel; MAKEFLAGS: parallel compilation within each package
RUN    dnf -y install libcurl-devel libxml2-devel geos-devel openssl-devel xmlsec1-devel \
              libtool-ltdl-devel libjpeg-turbo-devel harfbuzz-devel fribidi-devel freetype-devel \
              udunits2-devel libpng-devel libtiff-devel gdal-devel proj-devel sqlite-devel && \
       export MAKEFLAGS="-j$(nproc)" && \
       Rscript -e 'options(Ncpus=parallel::detectCores(), repos=c(CRAN="http://cran.rstudio.com/")); \
                   install.packages(c("ape", "seqinr", "XML", "gplots", "ggplot2", "LiblineaR", "xtable", "mRMRe"), dependencies=TRUE); \
                   if(!requireNamespace("BiocManager", quietly=TRUE)){install.packages("BiocManager", dependencies=TRUE)}; \
                   BiocManager::install(c("Biostrings", "annotate", "UniProt.ws", "biomaRt", "pwalign"), Ncpus=getOption("Ncpus"))' && \
       Rscript -e 'pkgs <- c("ape", "seqinr", "XML", "gplots", "ggplot2", "LiblineaR", "xtable", "mRMRe", "Biostrings", "annotate", "UniProt.ws", "biomaRt", "pwalign"); \
                   missing <- pkgs[!sapply(pkgs, requireNamespace, quietly=TRUE)]; \
                   if (length(missing)) stop("Failed to install: ", paste(missing, collapse=", "))' && \
       dnf clean all
