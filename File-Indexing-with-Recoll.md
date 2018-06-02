## Troubleshooting

If there is a breaking update of the database format, stop the `recoll` user service, index from scratch with

    recollindex -z

then restart the `recoll` user service.