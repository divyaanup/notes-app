<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head, Link, useForm } from '@inertiajs/vue3';

defineProps({
    notes: {
        type: Array,
        required: true,
    },
});

const form = useForm({});

const deleteNote = (id) => {
    if (confirm('Are you sure you want to delete this note?')) {
        form.delete(route('notes.destroy', id));
    }
};
</script>

<template>
    <Head title="Notes Index" />

    <AuthenticatedLayout>
        <template #header>
            <div class="flex items-center justify-between">
                <h2 class="text-xl font-semibold leading-tight text-gray-800 dark:text-gray-200">
                    Notes
                </h2>
                <Link
                    :href="route('notes.create')"
                    class="rounded-md bg-indigo-600 px-4 py-2 text-sm font-semibold text-white shadow-sm hover:bg-indigo-500 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-indigo-600"
                >
                    Create Note
                </Link>
            </div>
        </template>

        <div class="py-12">
            <div class="mx-auto max-w-7xl sm:px-6 lg:px-8">
                <div class="overflow-hidden bg-white shadow-sm sm:rounded-lg dark:bg-gray-800">
                    <div class="p-6 text-gray-900 dark:text-gray-100">
                        <div v-if="notes.length === 0" class="text-center text-gray-500 dark:text-gray-400">
                            No notes found. Create your first one!
                        </div>
                        <div v-else class="grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
                            <div v-for="note in notes" :key="note.id" class="flex flex-col flex-wrap justify-between rounded-lg border border-gray-200 bg-white p-6 shadow-sm dark:border-gray-700 dark:bg-gray-800">
                                <div>
                                    <h5 class="mb-2 truncate text-2xl font-bold tracking-tight text-gray-900 dark:text-white">{{ note.title }}</h5>
                                    <p class="mb-3 line-clamp-3 font-normal text-gray-700 dark:text-gray-400">{{ note.content }}</p>
                                </div>
                                <div class="mt-4 flex gap-x-4">
                                   <Link
                                        :href="route('notes.show', note.id)"
                                        class="text-sm font-medium text-indigo-600 hover:text-indigo-500 dark:text-indigo-400 dark:hover:text-indigo-300"
                                    >
                                        View
                                    </Link>
                                    <Link
                                        :href="route('notes.edit', note.id)"
                                        class="text-sm font-medium text-yellow-600 hover:text-yellow-500 dark:text-yellow-400 dark:hover:text-yellow-300"
                                    >
                                        Edit
                                    </Link>
                                    <button
                                        @click="deleteNote(note.id)"
                                        class="text-sm font-medium text-red-600 hover:text-red-500 dark:text-red-400 dark:hover:text-red-300"
                                    >
                                        Delete
                                    </button>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </AuthenticatedLayout>
</template>
