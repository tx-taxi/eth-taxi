# Footer assets only. The root Dockerfile remains the normal full build.
FROM bpn8qiiwpue9znqhmhigwyrh:eb7dcf0ccb0cf34c21d404b365932b77c133830b
USER root
COPY frontend/src/resources/urouter-footer.js /app/public/resources/urouter-footer.js
COPY frontend/src/resources/urouter/ /app/public/resources/urouter/
COPY deploy/urouter-footer/patch.cjs /tmp/patch-urouter-footer.cjs
RUN node /tmp/patch-urouter-footer.cjs /app/public eth 22a4362d9760c10e && rm /tmp/patch-urouter-footer.cjs
USER root
