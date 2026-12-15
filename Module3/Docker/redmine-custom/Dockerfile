FROM redmine:6.1

USER root

RUN git clone --depth 1 https://github.com/farend/redmine_theme_farend_bleuclair.git \
        /usr/src/redmine/themes/farend_bleuclair

USER redmine
